# PRD-002: AI_Funnels Database Schema

**Document Version:** 1.0  
**Last Updated:** 2026-05-08  
**Status:** Draft  
**Author:** Product Team  

---

## 1. Overview

This document defines the complete database schema for AI_Funnels using MariaDB 11.x. The schema is designed to support multi-tenant SaaS architecture with workspace-based data isolation.

### Design Principles

1. **Multi-Tenancy:** Every table includes `workspace_id` for row-level security
2. **Audit Trail:** `created_at` and `updated_at` on all tables
3. **Soft Deletes:** `deleted_at` for recoverable deletions
4. **Data Integrity:** Foreign key constraints with proper indexing
5. **Scalability:** Partitioning support for high-volume tables

---

## 2. Entity Relationship Diagram

```
┌────────────────────────────────────────────────────────────────────────────────┐
│                           AI_FUNNELS DATABASE                                    │
└────────────────────────────────────────────────────────────────────────────────┘

┌──────────────┐         ┌──────────────┐         ┌──────────────┐
│    USERS     │────────▶│  WORKSPACE   │◀────────▶│  MEMBERSHIP  │
│  (Auth)      │         │    (Root)    │         │   (Users↔WS) │
└──────────────┘         └──────┬───────┘         └──────────────┘
                                │
        ┌───────────────┬───────┴───────┬─────────────────┐
        │               │               │                 │
        ▼               ▼               ▼                 ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│   FUNNELS    │  │   CONTACTS   │  │   PRODUCTS   │  │ INTEGRATIONS │
│              │  │              │  │              │  │   (Webhooks) │
└──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └──────────────┘
       │                 │                 │
       │          ┌──────┴──────┐          │
       │          │             │          │
       ▼          ▼             ▼          ▼
┌──────────────┐┌────────────┐┌──────────┐┌──────────────┐
│    PAGES     ││ CAMPAIGNS  ││  ORDERS  ││  SUBSCRIPTIONS│
│              ││            ││          ││              │
└──────┬───────┘└────────────┘└─────┬────┘└──────────────┘
       │                           │
       ▼                           ▼
┌──────────────┐            ┌──────────────┐
│   ELEMENTS   │            │ TRANSACTIONS │
│              │            │              │
└──────────────┘            └──────────────┘

┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ AI_GENERATE │  │   EMAILS     │  │ ANALYTICS    │  │ EXPERIMENTS  │
│   (AI Jobs)  │  │              │  │   EVENTS     │  │   (A/B Test) │
└──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘
```

---

## 3. Core Tables

### 3.1 Users Table

Stores authentication information for all platform users.

```sql
-- Users: Platform-level authentication
CREATE TABLE users (
    id VARCHAR(36) PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    password_hash VARCHAR(255), -- NULL for OAuth users
    avatar_url VARCHAR(500),
    
    -- OAuth fields
    google_id VARCHAR(100),
    github_id VARCHAR(100),
    
    -- Profile
    timezone VARCHAR(50) DEFAULT 'UTC',
    locale VARCHAR(10) DEFAULT 'en-US',
    
    -- Security
    email_verified BOOLEAN DEFAULT FALSE,
    email_verified_at TIMESTAMP NULL,
    last_login_at TIMESTAMP NULL,
    failed_login_attempts INT DEFAULT 0,
    locked_until TIMESTAMP NULL,
    
    -- MFA
    mfa_enabled BOOLEAN DEFAULT FALSE,
    mfa_secret VARCHAR(255),
    
    -- Status
    status ENUM('active', 'suspended', 'deactivated') DEFAULT 'active',
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP NULL,
    
    -- Indexes
    INDEX idx_users_email (email),
    INDEX idx_users_google_id (google_id),
    INDEX idx_users_github_id (github_id),
    INDEX idx_users_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 3.2 Workspaces Table

Top-level organizational unit. All data belongs to a workspace.

```sql
-- Workspaces: Multi-tenant root entity
CREATE TABLE workspaces (
    id VARCHAR(36) PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    slug VARCHAR(100) NOT NULL UNIQUE,
    description TEXT,
    
    -- Branding
    logo_url VARCHAR(500),
    favicon_url VARCHAR(500),
    primary_color VARCHAR(7) DEFAULT '#3B82F6',
    secondary_color VARCHAR(7) DEFAULT '#10B981',
    
    -- Settings
    timezone VARCHAR(50) DEFAULT 'UTC',
    currency VARCHAR(3) DEFAULT 'USD',
    date_format VARCHAR(20) DEFAULT 'MM/DD/YYYY',
    
    -- Billing
    plan ENUM('free', 'starter', 'pro', 'enterprise') DEFAULT 'free',
    plan_expires_at TIMESTAMP NULL,
    stripe_customer_id VARCHAR(100),
    stripe_subscription_id VARCHAR(100),
    
    -- Usage limits (cached for performance)
    contacts_limit INT DEFAULT 500,
    funnels_limit INT DEFAULT 3,
    emails_limit INT DEFAULT 1000,
    ai_generations_limit INT DEFAULT 50,
    
    -- Settings JSON for extensibility
    settings JSON,
    
    -- Owner reference
    owner_id VARCHAR(36) NOT NULL,
    
    -- Status
    status ENUM('active', 'suspended', 'cancelled') DEFAULT 'active',
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP NULL,
    
    -- Foreign Keys
    FOREIGN KEY (owner_id) REFERENCES users(id) ON DELETE RESTRICT,
    
    -- Indexes
    INDEX idx_workspaces_slug (slug),
    INDEX idx_workspaces_owner (owner_id),
    INDEX idx_workspaces_plan (plan),
    INDEX idx_workspaces_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 3.3 Workspace Members Table

Junction table for many-to-many user-workspace relationship with roles.

```sql
-- Workspace Members: User roles within workspaces
CREATE TABLE workspace_members (
    id VARCHAR(36) PRIMARY KEY,
    workspace_id VARCHAR(36) NOT NULL,
    user_id VARCHAR(36) NOT NULL,
    role ENUM('owner', 'admin', 'editor', 'viewer') DEFAULT 'editor',
    
    -- Invitations
    invited_by VARCHAR(36),
    invited_at TIMESTAMP,
    accepted_at TIMESTAMP,
    
    -- Status
    status ENUM('active', 'pending', 'suspended', 'removed') DEFAULT 'pending',
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    -- Foreign Keys
    FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (invited_by) REFERENCES users(id) ON DELETE SET NULL,
    
    -- Constraints
    UNIQUE KEY unique_workspace_member (workspace_id, user_id),
    
    -- Indexes
    INDEX idx_workspace_members_user (user_id),
    INDEX idx_workspace_members_status (status),
    INDEX idx_workspace_members_role (role)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

## 4. Funnel & Page Tables

### 4.1 Funnels Table

Core entity representing a marketing funnel.

```sql
-- Funnels: Marketing funnel definitions
CREATE TABLE funnels (
    id VARCHAR(36) PRIMARY KEY,
    workspace_id VARCHAR(36) NOT NULL,
    
    -- Basic info
    name VARCHAR(200) NOT NULL,
    slug VARCHAR(150) NOT NULL,
    description TEXT,
    
    -- Type classification
    category ENUM('landing', 'sales', 'webinar', 'membership', 'booking', 'checkout', 'custom') DEFAULT 'landing',
    industry VARCHAR(100), -- For AI generation context
    goal ENUM('leads', 'sales', 'webinar_registrations', 'bookings', 'membership_signups', 'downloads') DEFAULT 'leads',
    
    -- Status
    status ENUM('draft', 'testing', 'published', 'archived') DEFAULT 'draft',
    published_at TIMESTAMP NULL,
    
    -- Statistics (denormalized for performance)
    total_visitors BIGINT DEFAULT 0,
    total_conversions BIGINT DEFAULT 0,
    conversion_rate DECIMAL(5,4) DEFAULT 0.0000, -- Computed field
    revenue_generated DECIMAL(15,2) DEFAULT 0.00,
    
    -- AI Generation metadata
    ai_generated BOOLEAN DEFAULT FALSE,
    ai_generation_id VARCHAR(36),
    
    -- SEO / Meta
    meta_title VARCHAR(200),
    meta_description VARCHAR(500),
    meta_image_url VARCHAR(500),
    og_title VARCHAR(200),
    og_description VARCHAR(500),
    
    -- Domain settings
    custom_domain VARCHAR(255),
    subdomain VARCHAR(100) GENERATED ALWAYS AS (slug) STORED,
    
    -- Settings JSON
    settings JSON,
    
    -- Created by
    created_by VARCHAR(36) NOT NULL,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP NULL,
    
    -- Foreign Keys
    FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE,
    FOREIGN KEY (created_by) REFERENCES users(id) ON DELETE RESTRICT,
    
    -- Constraints
    UNIQUE KEY unique_workspace_slug (workspace_id, slug),
    
    -- Indexes
    INDEX idx_funnels_workspace (workspace_id),
    INDEX idx_funnels_status (status),
    INDEX idx_funnels_category (category),
    INDEX idx_funnels_ai_generated (ai_generated)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 4.2 Pages Table

Individual pages within a funnel.

```sql
-- Pages: Funnel pages
CREATE TABLE pages (
    id VARCHAR(36) PRIMARY KEY,
    funnel_id VARCHAR(36) NOT NULL,
    workspace_id VARCHAR(36) NOT NULL,
    
    -- Basic info
    name VARCHAR(200) NOT NULL,
    slug VARCHAR(150) NOT NULL,
    title VARCHAR(200),
    description TEXT,
    
    -- Page type
    type ENUM('optin', 'sales', 'checkout', 'upsell', 'downsell', 'thank_you', 'webinar', 'membership', 'custom') DEFAULT 'optin',
    
    -- Step in funnel (for ordering)
    step_number INT DEFAULT 1,
    
    -- Content JSON (layout structure)
    content JSON NOT NULL, -- Stores element tree structure
    
    -- Styling
    fonts JSON, -- [{family, weights, variant}, ...]
    colors JSON, -- {primary, secondary, background, text, accent}
    global_css TEXT,
    
    -- Settings
    settings JSON, -- {hideHeader, hideFooter, password, etc.}
    
    -- SEO
    meta_title VARCHAR(200),
    meta_description VARCHAR(500),
    meta_keywords VARCHAR(500),
    meta_robots VARCHAR(100) DEFAULT 'index, follow',
    canonical_url VARCHAR(500),
    
    -- Status
    status ENUM('draft', 'published', 'archived') DEFAULT 'draft',
    published_at TIMESTAMP NULL,
    published_version VARCHAR(36), -- Reference to page_versions
    
    -- Statistics (denormalized)
    views_count BIGINT DEFAULT 0,
    unique_visitors BIGINT DEFAULT 0,
    conversions_count BIGINT DEFAULT 0,
    conversion_rate DECIMAL(5,4) DEFAULT 0.0000,
    avg_time_on_page DECIMAL(10,2) DEFAULT 0.00,
    
    -- A/B Testing
    experiment_id VARCHAR(36), -- Currently running experiment
    is_control BOOLEAN DEFAULT TRUE, -- For experiment variants
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP NULL,
    
    -- Foreign Keys
    FOREIGN KEY (funnel_id) REFERENCES funnels(id) ON DELETE CASCADE,
    FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE,
    
    -- Constraints
    UNIQUE KEY unique_funnel_page_slug (funnel_id, slug),
    
    -- Indexes
    INDEX idx_pages_funnel (funnel_id),
    INDEX idx_pages_workspace (workspace_id),
    INDEX idx_pages_status (status),
    INDEX idx_pages_published (published_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 4.3 Page Versions Table

Version history for pages (audit trail + rollback capability).

```sql
-- Page Versions: Historical versions of pages
CREATE TABLE page_versions (
    id VARCHAR(36) PRIMARY KEY,
    page_id VARCHAR(36) NOT NULL,
    workspace_id VARCHAR(36) NOT NULL,
    
    -- Snapshot of content
    content JSON NOT NULL,
    fonts JSON,
    colors JSON,
    global_css TEXT,
    settings JSON,
    
    -- Metadata
    version_number INT NOT NULL,
    name VARCHAR(200), -- e.g., "Before pricing change"
    notes TEXT,
    
    -- Created by
    created_by VARCHAR(36) NOT NULL,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- Foreign Keys
    FOREIGN KEY (page_id) REFERENCES pages(id) ON DELETE CASCADE,
    FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE,
    FOREIGN KEY (created_by) REFERENCES users(id) ON DELETE RESTRICT,
    
    -- Constraints
    UNIQUE KEY unique_page_version (page_id, version_number),
    
    -- Indexes
    INDEX idx_page_versions_page (page_id),
    INDEX idx_page_versions_workspace (workspace_id),
    INDEX idx_page_versions_created (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 4.4 Elements Table

Reusable element definitions for the page builder.

```sql
-- Elements: Page builder elements
CREATE TABLE elements (
    id VARCHAR(36) PRIMARY KEY,
    page_id VARCHAR(36) NOT NULL,
    workspace_id VARCHAR(36) NOT NULL,
    funnel_id VARCHAR(36) NOT NULL,
    
    -- Element type
    type ENUM('container', 'section', 'row', 'column', 
              'text', 'heading', 'image', 'button', 'form', 
              'video', 'countdown', 'progress', 'testimonial',
              'pricing', 'checkout', 'order_bump', 'upsell',
              'divider', 'spacer', 'icon', 'html', 'custom') NOT NULL,
    
    -- Hierarchy
    parent_id VARCHAR(36),
    sort_order INT NOT NULL DEFAULT 0,
    
    -- Configuration
    name VARCHAR(200),
    content JSON, -- Type-specific content (text, src, etc.)
    
    -- Styling
    styles JSON, -- {padding, margin, background, color, etc.}
    responsive_styles JSON, -- {mobile: {}, tablet: {}}
    
    -- Visibility & conditions
    visibility JSON, -- {devices: ['desktop', 'mobile'], conditions: [...]}
    animation JSON, -- {type: 'fade', duration: 500, delay: 0}
    
    -- Event handlers
    actions JSON, -- [{event: 'click', action: 'navigate', ...}]
    
    -- AI metadata
    ai_suggestion_id VARCHAR(36), -- If element came from AI
    
    -- Status
    is_hidden BOOLEAN DEFAULT FALSE,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP NULL,
    
    -- Foreign Keys
    FOREIGN KEY (page_id) REFERENCES pages(id) ON DELETE CASCADE,
    FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE,
    FOREIGN KEY (funnel_id) REFERENCES funnels(id) ON DELETE CASCADE,
    FOREIGN KEY (parent_id) REFERENCES elements(id) ON DELETE SET NULL,
    
    -- Indexes
    INDEX idx_elements_page (page_id),
    INDEX idx_elements_workspace (workspace_id),
    INDEX idx_elements_type (type),
    INDEX idx_elements_parent (parent_id),
    INDEX idx_elements_sort (page_id, parent_id, sort_order)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

## 5. Contact & CRM Tables

### 5.1 Contacts Table

Leads and customers.

```sql
-- Contacts: Leads and customers
CREATE TABLE contacts (
    id VARCHAR(36) PRIMARY KEY,
    workspace_id VARCHAR(36) NOT NULL,
    
    -- Basic info
    email VARCHAR(255) NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    phone VARCHAR(50),
    
    -- Profile
    avatar_url VARCHAR(500),
    company VARCHAR(200),
    job_title VARCHAR(100),
    industry VARCHAR(100),
    
    -- Address
    address_line1 VARCHAR(255),
    address_line2 VARCHAR(255),
    city VARCHAR(100),
    state VARCHAR(100),
    postal_code VARCHAR(20),
    country VARCHAR(2), -- ISO country code
    
    -- Marketing
    tags JSON, -- ['vip', 'newsletter', 'webinar-attended']
    lead_source VARCHAR(100), -- 'google', 'facebook', 'referral'
    lead_score INT DEFAULT 0, -- 0-100
    lead_status ENUM('new', 'contacted', 'qualified', 'converted', 'churned') DEFAULT 'new',
    
    -- Engagement
    last_activity_at TIMESTAMP NULL,
    last_email_sent_at TIMESTAMP NULL,
    last_email_opened_at TIMESTAMP NULL,
    last_page_view_at TIMESTAMP NULL,
    
    -- Subscription
    email_subscribed BOOLEAN DEFAULT TRUE,
    unsubscribed_at TIMESTAMP NULL,
    unsubscribe_reason VARCHAR(100),
    
    -- Custom fields JSON (flexible schema)
    custom_fields JSON,
    
    -- GDPR / CCPA
    consented_at TIMESTAMP NULL,
    consent_source VARCHAR(100),
    
    -- Status
    status ENUM('active', 'unsubscribed', 'bounced', 'complained', 'deleted') DEFAULT 'active',
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP NULL,
    
    -- Foreign Keys
    FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE,
    
    -- Constraints
    UNIQUE KEY unique_workspace_contact (workspace_id, email),
    
    -- Indexes
    INDEX idx_contacts_workspace (workspace_id),
    INDEX idx_contacts_email (email),
    INDEX idx_contacts_status (status),
    INDEX idx_contacts_lead_score (lead_score),
    INDEX idx_contacts_created (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 5.2 Contact Funnel History Table

Tracks which funnels a contact has been through.

```sql
-- Contact Funnel History: Funnel entries per contact
CREATE TABLE contact_funnel_history (
    id VARCHAR(36) PRIMARY KEY,
    contact_id VARCHAR(36) NOT NULL,
    funnel_id VARCHAR(36) NOT NULL,
    workspace_id VARCHAR(36) NOT NULL,
    
    -- First visit info
    first_page_id VARCHAR(36),
    first_visited_at TIMESTAMP,
    first_referrer VARCHAR(500),
    first_utm_source VARCHAR(100),
    first_utm_medium VARCHAR(100),
    first_utm_campaign VARCHAR(100),
    
    -- Conversion
    converted_at TIMESTAMP NULL,
    converted_value DECIMAL(12,2) DEFAULT 0.00,
    
    -- Metadata
    visit_count INT DEFAULT 1,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    -- Foreign Keys
    FOREIGN KEY (contact_id) REFERENCES contacts(id) ON DELETE CASCADE,
    FOREIGN KEY (funnel_id) REFERENCES funnels(id) ON DELETE CASCADE,
    FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE,
    FOREIGN KEY (first_page_id) REFERENCES pages(id) ON DELETE SET NULL,
    
    -- Indexes
    INDEX idx_cfh_contact (contact_id),
    INDEX idx_cfh_funnel (funnel_id),
    INDEX idx_cfh_converted (converted_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 5.3 Segments Table

Dynamic contact segments.

```sql
-- Segments: Dynamic contact groups
CREATE TABLE segments (
    id VARCHAR(36) PRIMARY KEY,
    workspace_id VARCHAR(36) NOT NULL,
    
    -- Basic info
    name VARCHAR(200) NOT NULL,
    description TEXT,
    
    -- Filter criteria JSON (stored for reference)
    criteria JSON NOT NULL, -- {conditions: [{field, operator, value}, ...], operator: 'AND'}
    
    -- Segment query (generated SQL for execution)
    segment_query TEXT,
    
    -- Cached stats (updated periodically)
    contact_count INT DEFAULT 0,
    last_calculated_at TIMESTAMP NULL,
    
    -- Status
    status ENUM('active', 'archived') DEFAULT 'active',
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    -- Foreign Keys
    FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE,
    
    -- Indexes
    INDEX idx_segments_workspace (workspace_id),
    INDEX idx_segments_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

## 6. Marketing Tables

### 6.1 Campaigns Table

Email marketing campaigns.

```sql
-- Campaigns: Email marketing campaigns
CREATE TABLE campaigns (
    id VARCHAR(36) PRIMARY KEY,
    workspace_id VARCHAR(36) NOT NULL,
    
    -- Basic info
    name VARCHAR(200) NOT NULL,
    subject VARCHAR(255) NOT NULL,
    preheader VARCHAR(255),
    
    -- From settings
    from_name VARCHAR(100),
    from_email VARCHAR(255),
    reply_to VARCHAR(255),
    
    -- Content
    content_html TEXT,
    content_text TEXT,
    template_id VARCHAR(36), -- Reference to templates table
    
    -- Recipients
    segment_ids JSON, -- Array of segment IDs
    contact_ids JSON, -- Override: specific contacts
    exclude_segment_ids JSON, -- Exclusions
    
    -- Scheduling
    send_at TIMESTAMP NULL, -- NULL = draft
    timezone VARCHAR(50) DEFAULT 'UTC',
    is_scheduled BOOLEAN DEFAULT FALSE,
    
    -- Status
    status ENUM('draft', 'scheduled', 'sending', 'sent', 'paused', 'cancelled') DEFAULT 'draft',
    
    -- Statistics (denormalized)
    recipient_count INT DEFAULT 0,
    sent_count INT DEFAULT 0,
    delivered_count INT DEFAULT 0,
    bounced_count INT DEFAULT 0,
    opened_count INT DEFAULT 0,
    unique_opens INT DEFAULT 0,
    clicked_count INT DEFAULT 0,
    unique_clicks INT DEFAULT 0,
    unsubscribed_count INT DEFAULT 0,
    complained_count INT DEFAULT 0,
    open_rate DECIMAL(5,2) DEFAULT 0.00,
    click_rate DECIMAL(5,2) DEFAULT 0.00,
    
    -- Settings
    settings JSON,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    -- Foreign Keys
    FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE,
    
    -- Indexes
    INDEX idx_campaigns_workspace (workspace_id),
    INDEX idx_campaigns_status (status),
    INDEX idx_campaigns_send_at (send_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 6.2 Emails Table

Individual emails sent via campaigns or automations.

```sql
-- Emails: Individual email records
CREATE TABLE emails (
    id VARCHAR(36) PRIMARY KEY,
    workspace_id VARCHAR(36) NOT NULL,
    campaign_id VARCHAR(36),
    automation_id VARCHAR(36),
    contact_id VARCHAR(36) NOT NULL,
    
    -- Content snapshot
    subject VARCHAR(255),
    from_email VARCHAR(255),
    to_email VARCHAR(255),
    content_html TEXT,
    content_text TEXT,
    
    -- Tracking
    message_id VARCHAR(255), -- Provider message ID
    
    -- Events
    sent_at TIMESTAMP NULL,
    delivered_at TIMESTAMP NULL,
    opened_at TIMESTAMP NULL,
    clicked_at TIMESTAMP NULL,
    bounced_at TIMESTAMP NULL,
    complained_at TIMESTAMP NULL,
    unsubscribed_at TIMESTAMP NULL,
    
    -- UTM tracking
    utm_source VARCHAR(100),
    utm_medium VARCHAR(100) DEFAULT 'email',
    utm_campaign VARCHAR(100),
    
    -- Status
    status ENUM('pending', 'sent', 'delivered', 'opened', 'clicked', 'bounced', 'complained', 'dropped') DEFAULT 'pending',
    bounce_reason VARCHAR(255),
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- Foreign Keys
    FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE,
    FOREIGN KEY (campaign_id) REFERENCES campaigns(id) ON DELETE SET NULL,
    FOREIGN KEY (contact_id) REFERENCES contacts(id) ON DELETE CASCADE,
    
    -- Indexes
    INDEX idx_emails_workspace (workspace_id),
    INDEX idx_emails_campaign (campaign_id),
    INDEX idx_emails_contact (contact_id),
    INDEX idx_emails_status (status),
    INDEX idx_emails_sent (sent_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

## 7. E-Commerce Tables

### 7.1 Products Table

Products available for sale.

```sql
-- Products: Sellable products/services
CREATE TABLE products (
    id VARCHAR(36) PRIMARY KEY,
    workspace_id VARCHAR(36) NOT NULL,
    
    -- Basic info
    name VARCHAR(200) NOT NULL,
    slug VARCHAR(150) NOT NULL,
    description TEXT,
    description_html TEXT,
    
    -- Media
    image_url VARCHAR(500),
    gallery_urls JSON, -- Array of image URLs
    
    -- Pricing
    price DECIMAL(12,2) NOT NULL,
    compare_at_price DECIMAL(12,2), -- "Original" price
    currency VARCHAR(3) DEFAULT 'USD',
    
    -- Type
    type ENUM('one_time', 'subscription', 'digital', 'physical', 'service') DEFAULT 'one_time',
    
    -- Subscription settings (if type=subscription)
    billing_interval ENUM('day', 'week', 'month', 'year'),
    billing_interval_count INT DEFAULT 1, -- Every X weeks/months
    trial_days INT DEFAULT 0,
    
    -- Inventory (if type=physical)
    inventory_quantity INT DEFAULT 0,
    inventory_policy ENUM('continue', 'deny') DEFAULT 'deny',
    sku VARCHAR(100),
    
    -- Fulfilment
    fulfillment_type ENUM('automatic', 'manual', 'shipped') DEFAULT 'automatic',
    
    -- Settings
    settings JSON, -- {weight, dimensions, shipping, taxes}
    
    -- Status
    status ENUM('active', 'draft', 'archived') DEFAULT 'draft',
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP NULL,
    
    -- Foreign Keys
    FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE,
    
    -- Constraints
    UNIQUE KEY unique_workspace_product_slug (workspace_id, slug),
    
    -- Indexes
    INDEX idx_products_workspace (workspace_id),
    INDEX idx_products_status (status),
    INDEX idx_products_type (type)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 7.2 Orders Table

Customer orders.

```sql
-- Orders: Purchase orders
CREATE TABLE orders (
    id VARCHAR(36) PRIMARY KEY,
    workspace_id VARCHAR(36) NOT NULL,
    contact_id VARCHAR(36) NOT NULL,
    funnel_id VARCHAR(36), -- Source funnel
    page_id VARCHAR(36), -- Conversion page
    
    -- Order number
    order_number VARCHAR(50) NOT NULL, -- e.g., "AF-2024-0001"
    
    -- Pricing
    subtotal DECIMAL(12,2) NOT NULL DEFAULT 0.00,
    tax_amount DECIMAL(12,2) DEFAULT 0.00,
    shipping_amount DECIMAL(12,2) DEFAULT 0.00,
    discount_amount DECIMAL(12,2) DEFAULT 0.00,
    total_amount DECIMAL(12,2) NOT NULL DEFAULT 0.00,
    currency VARCHAR(3) NOT NULL DEFAULT 'USD',
    
    -- Status
    status ENUM('pending', 'processing', 'paid', 'fulfilled', 'refunded', 'cancelled', 'failed') DEFAULT 'pending',
    fulfillment_status ENUM('unfulfilled', 'partial', 'fulfilled') DEFAULT 'unfulfilled',
    payment_status ENUM('pending', 'authorized', 'paid', 'refunded', 'partially_refunded', 'failed') DEFAULT 'pending',
    
    -- Customer info (snapshot at time of order)
    customer_email VARCHAR(255),
    customer_first_name VARCHAR(100),
    customer_last_name VARCHAR(100),
    customer_phone VARCHAR(50),
    
    -- Billing address
    billing_address JSON,
    
    -- Shipping address
    shipping_address JSON,
    shipping_method VARCHAR(100),
    
    -- Payment
    payment_provider ENUM('stripe', 'paypal', 'manual') DEFAULT 'stripe',
    payment_intent_id VARCHAR(100), -- Stripe payment intent ID
    
    -- Tracking
    utm_source VARCHAR(100),
    utm_medium VARCHAR(100),
    utm_campaign VARCHAR(100),
    referrer VARCHAR(500),
    ip_address VARCHAR(45),
    user_agent TEXT,
    
    -- Notes
    notes TEXT,
    internal_notes TEXT,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    paid_at TIMESTAMP NULL,
    fulfilled_at TIMESTAMP NULL,
    cancelled_at TIMESTAMP NULL,
    
    -- Foreign Keys
    FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE,
    FOREIGN KEY (contact_id) REFERENCES contacts(id) ON DELETE RESTRICT,
    FOREIGN KEY (funnel_id) REFERENCES funnels(id) ON DELETE SET NULL,
    FOREIGN KEY (page_id) REFERENCES pages(id) ON DELETE SET NULL,
    
    -- Constraints
    UNIQUE KEY unique_order_number (workspace_id, order_number),
    
    -- Indexes
    INDEX idx_orders_workspace (workspace_id),
    INDEX idx_orders_contact (contact_id),
    INDEX idx_orders_funnel (funnel_id),
    INDEX idx_orders_status (status),
    INDEX idx_orders_created (created_at),
    INDEX idx_orders_payment_intent (payment_intent_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 7.3 Order Items Table

Line items in an order.

```sql
-- Order Items: Line items
CREATE TABLE order_items (
    id VARCHAR(36) PRIMARY KEY,
    order_id VARCHAR(36) NOT NULL,
    workspace_id VARCHAR(36) NOT NULL,
    product_id VARCHAR(36), -- NULL for custom items
    
    -- Item details (snapshot)
    product_name VARCHAR(200) NOT NULL,
    product_sku VARCHAR(100),
    product_image_url VARCHAR(500),
    
    -- Pricing
    quantity INT NOT NULL DEFAULT 1,
    unit_price DECIMAL(12,2) NOT NULL,
    total_price DECIMAL(12,2) NOT NULL,
    
    -- Type
    is_upsell BOOLEAN DEFAULT FALSE,
    is_order_bump BOOLEAN DEFAULT FALSE,
    original_order_item_id VARCHAR(36), -- For upsell, reference to main item
    
    -- Fulfillment
    fulfillment_status ENUM('pending', 'fulfilled', 'refunded') DEFAULT 'pending',
    fulfilled_quantity INT DEFAULT 0,
    
    -- Metadata
    metadata JSON, -- Product options, variants, etc.
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    -- Foreign Keys
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
    FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE SET NULL,
    
    -- Indexes
    INDEX idx_order_items_order (order_id),
    INDEX idx_order_items_product (product_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 7.4 Transactions Table

Payment transactions.

```sql
-- Transactions: Payment transactions
CREATE TABLE transactions (
    id VARCHAR(36) PRIMARY KEY,
    workspace_id VARCHAR(36) NOT NULL,
    order_id VARCHAR(36) NOT NULL,
    contact_id VARCHAR(36) NOT NULL,
    
    -- Transaction details
    type ENUM('charge', 'refund', 'authorization', 'capture', 'void') DEFAULT 'charge',
    amount DECIMAL(12,2) NOT NULL,
    currency VARCHAR(3) NOT NULL DEFAULT 'USD',
    status ENUM('pending', 'succeeded', 'failed', 'cancelled') DEFAULT 'pending',
    
    -- Provider info
    provider ENUM('stripe', 'paypal', 'manual') NOT NULL,
    provider_transaction_id VARCHAR(100), -- Stripe charge ID, PayPal transaction ID
    provider_payment_method_id VARCHAR(100),
    
    -- Payment method snapshot
    payment_method_type ENUM('card', 'bank_transfer', 'paypal', 'apple_pay', 'google_pay'),
    payment_method_last4 VARCHAR(4),
    payment_method_brand VARCHAR(50), -- visa, mastercard, etc.
    
    -- Failure info
    failure_reason VARCHAR(255),
    failure_code VARCHAR(50),
    
    -- Receipt
    receipt_url VARCHAR(500),
    
    -- Metadata
    metadata JSON,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    processed_at TIMESTAMP NULL,
    
    -- Foreign Keys
    FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE,
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
    FOREIGN KEY (contact_id) REFERENCES contacts(id) ON DELETE RESTRICT,
    
    -- Indexes
    INDEX idx_transactions_workspace (workspace_id),
    INDEX idx_transactions_order (order_id),
    INDEX idx_transactions_provider_id (provider_transaction_id),
    INDEX idx_transactions_created (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 7.5 Subscriptions Table

Active subscriptions (if subscription products).

```sql
-- Subscriptions: Active subscriptions
CREATE TABLE subscriptions (
    id VARCHAR(36) PRIMARY KEY,
    workspace_id VARCHAR(36) NOT NULL,
    contact_id VARCHAR(36) NOT NULL,
    order_id VARCHAR(36) NOT NULL, -- Original order
    product_id VARCHAR(36) NOT NULL,
    
    -- Status
    status ENUM('active', 'past_due', 'cancelled', 'paused', 'trialing') DEFAULT 'active',
    cancel_at_period_end BOOLEAN DEFAULT FALSE,
    
    -- Billing
    current_period_start TIMESTAMP NOT NULL,
    current_period_end TIMESTAMP NOT NULL,
    trial_start TIMESTAMP NULL,
    trial_end TIMESTAMP NULL,
    
    -- Pricing
    plan_amount DECIMAL(12,2) NOT NULL,
    currency VARCHAR(3) NOT NULL DEFAULT 'USD',
    
    -- Provider
    provider ENUM('stripe', 'paypal') DEFAULT 'stripe',
    provider_subscription_id VARCHAR(100) NOT NULL, -- Stripe subscription ID
    
    -- Payment method
    default_payment_method_id VARCHAR(100),
    
    -- Cancellation
    cancelled_at TIMESTAMP NULL,
    cancellation_reason VARCHAR(255),
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    -- Foreign Keys
    FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE,
    FOREIGN KEY (contact_id) REFERENCES contacts(id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE RESTRICT,
    
    -- Indexes
    INDEX idx_subscriptions_workspace (workspace_id),
    INDEX idx_subscriptions_contact (contact_id),
    INDEX idx_subscriptions_status (status),
    INDEX idx_subscriptions_period_end (current_period_end)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

## 8. AI & Analytics Tables

### 8.1 AI Generations Table

Tracks all AI generation jobs.

```sql
-- AI Generations: AI generation job history
CREATE TABLE ai_generations (
    id VARCHAR(36) PRIMARY KEY,
    workspace_id VARCHAR(36) NOT NULL,
    user_id VARCHAR(36) NOT NULL,
    
    -- Generation type
    type ENUM('funnel', 'page', 'copy', 'image', 'layout', 'email', 'seo', 'custom') NOT NULL,
    
    -- Input
    prompt TEXT NOT NULL,
    context JSON, -- Additional context provided
    
    -- Output
    result JSON, -- Generated content
    result_funnel_id VARCHAR(36), -- If funnel generated
    result_page_id VARCHAR(36), -- If page generated
    
    -- Model info
    model VARCHAR(50), -- gpt-4o, claude-3.5-sonnet, etc.
    tokens_used INT,
    cost_usd DECIMAL(8,6), -- Estimated cost
    
    -- Status
    status ENUM('queued', 'processing', 'completed', 'failed', 'cancelled') DEFAULT 'queued',
    progress INT DEFAULT 0, -- 0-100
    error_message TEXT,
    
    -- Feedback
    user_rating INT, -- 1-5 stars
    user_feedback TEXT,
    
    -- Timestamps
    queued_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    started_at TIMESTAMP NULL,
    completed_at TIMESTAMP NULL,
    
    -- Foreign Keys
    FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE RESTRICT,
    FOREIGN KEY (result_funnel_id) REFERENCES funnels(id) ON DELETE SET NULL,
    FOREIGN KEY (result_page_id) REFERENCES pages(id) ON DELETE SET NULL,
    
    -- Indexes
    INDEX idx_ai_gen_workspace (workspace_id),
    INDEX idx_ai_gen_user (user_id),
    INDEX idx_ai_gen_type (type),
    INDEX idx_ai_gen_status (status),
    INDEX idx_ai_gen_created (queued_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 8.2 Analytics Events Table

High-volume event tracking (consider partitioning).

```sql
-- Analytics Events: High-volume event tracking
CREATE TABLE analytics_events (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    workspace_id VARCHAR(36) NOT NULL,
    
    -- Event classification
    event_type VARCHAR(100) NOT NULL, -- 'page_view', 'conversion', 'click', etc.
    event_category VARCHAR(50), -- 'funnel', 'email', 'payment'
    
    -- Source
    funnel_id VARCHAR(36),
    page_id VARCHAR(36),
    contact_id VARCHAR(36),
    session_id VARCHAR(100),
    
    -- Event data
    event_data JSON, -- Flexible event payload
    
    -- User/Visitor context
    ip_address VARBINARY(16), -- For IPv6 support
    user_agent TEXT,
    referrer VARCHAR(500),
    url VARCHAR(500),
    
    -- UTM parameters
    utm_source VARCHAR(100),
    utm_medium VARCHAR(100),
    utm_campaign VARCHAR(100),
    utm_content VARCHAR(100),
    utm_term VARCHAR(100),
    
    -- Device info (parsed from UA)
    device_type ENUM('desktop', 'tablet', 'mobile', 'unknown'),
    browser VARCHAR(50),
    os VARCHAR(50),
    country VARCHAR(2),
    
    -- Timestamp (high precision)
    event_time TIMESTAMP(3) DEFAULT CURRENT_TIMESTAMP(3),
    
    -- Foreign Keys
    FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE,
    FOREIGN KEY (funnel_id) REFERENCES funnels(id) ON DELETE SET NULL,
    FOREIGN KEY (page_id) REFERENCES pages(id) ON DELETE SET NULL,
    FOREIGN KEY (contact_id) REFERENCES contacts(id) ON DELETE SET NULL,
    
    -- Indexes
    INDEX idx_events_workspace (workspace_id),
    INDEX idx_events_type (event_type),
    INDEX idx_events_time (event_time),
    INDEX idx_events_funnel (funnel_id),
    INDEX idx_events_page (page_id),
    INDEX idx_events_contact (contact_id),
    INDEX idx_events_session (session_id),
    INDEX idx_events_utm (utm_source,utm_medium,utm_campaign)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci
PARTITION BY RANGE (UNIX_TIMESTAMP(event_time)) (
    PARTITION p202401 VALUES LESS THAN (UNIX_TIMESTAMP('2024-02-01')),
    PARTITION p202402 VALUES LESS THAN (UNIX_TIMESTAMP('2024-03-01')),
    PARTITION p202403 VALUES LESS THAN (UNIX_TIMESTAMP('2024-04-01')),
    -- Add partitions via event
);
```

### 8.3 Experiments Table

A/B testing experiments.

```sql
-- Experiments: A/B testing experiments
CREATE TABLE experiments (
    id VARCHAR(36) PRIMARY KEY,
    workspace_id VARCHAR(36) NOT NULL,
    funnel_id VARCHAR(36) NOT NULL,
    
    -- Basic info
    name VARCHAR(200) NOT NULL,
    hypothesis TEXT,
    
    -- Settings
    control_page_id VARCHAR(36) NOT NULL,
    variant_page_ids JSON NOT NULL, -- Array of page IDs
    traffic_split JSON DEFAULT '{"control": 50, "variant": 50}', -- Percentages
    
    -- Goals
    primary_goal ENUM('conversion', 'revenue', 'ctr', 'time_on_page') DEFAULT 'conversion',
    secondary_goals JSON, -- ['revenue', 'ctr']
    
    -- Status
    status ENUM('draft', 'running', 'paused', 'completed', 'cancelled') DEFAULT 'draft',
    
    -- Schedule
    start_date TIMESTAMP NULL,
    end_date TIMESTAMP NULL,
    min_sample_size INT DEFAULT 100, -- Per variant
    confidence_level DECIMAL(3,2) DEFAULT 0.95, -- 95%
    
    -- Results (updated periodically)
    winner_page_id VARCHAR(36),
    confidence DECIMAL(5,4), -- Statistical confidence
    improvement_pct DECIMAL(6,2), -- % improvement
    
    -- Statistics
    control_visitors INT DEFAULT 0,
    control_conversions INT DEFAULT 0,
    control_revenue DECIMAL(12,2) DEFAULT 0.00,
    variant_visitors INT DEFAULT 0,
    variant_conversions INT DEFAULT 0,
    variant_revenue DECIMAL(12,2) DEFAULT 0.00,
    
    -- AI insights
    ai_insights JSON,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    completed_at TIMESTAMP NULL,
    
    -- Foreign Keys
    FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE,
    FOREIGN KEY (funnel_id) REFERENCES funnels(id) ON DELETE CASCADE,
    FOREIGN KEY (control_page_id) REFERENCES pages(id) ON DELETE RESTRICT,
    
    -- Indexes
    INDEX idx_experiments_workspace (workspace_id),
    INDEX idx_experiments_funnel (funnel_id),
    INDEX idx_experiments_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 8.4 Predictions Table

AI prediction results for contacts/funnels.

```sql
-- Predictions: AI prediction results
CREATE TABLE predictions (
    id VARCHAR(36) PRIMARY KEY,
    workspace_id VARCHAR(36) NOT NULL,
    
    -- Prediction target
    target_type ENUM('contact', 'funnel', 'page', 'campaign') NOT NULL,
    target_id VARCHAR(36) NOT NULL,
    
    -- Prediction type
    prediction_type ENUM('churn', 'conversion', 'ltv', 'purchase_intent', 'engagement') NOT NULL,
    
    -- Result
    score DECIMAL(5,2), -- 0.00 - 100.00
    probability DECIMAL(5,4), -- 0.0000 - 1.0000
    predicted_value DECIMAL(12,2), -- For LTV predictions
    confidence ENUM('low', 'medium', 'high') DEFAULT 'medium',
    
    -- Factors (explainability)
    factors JSON, -- [{feature: 'engagement', weight: 0.35}, ...]
    
    -- Model info
    model_version VARCHAR(50),
    
    -- Actual outcome (for model retraining)
    actual_outcome BOOLEAN, -- Did they actually convert/churn?
    outcome_recorded_at TIMESTAMP NULL,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- Foreign Keys
    FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE,
    
    -- Indexes
    INDEX idx_predictions_workspace (workspace_id),
    INDEX idx_predictions_target (target_type, target_id),
    INDEX idx_predictions_type (prediction_type),
    INDEX idx_predictions_created (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

## 9. Integration Tables

### 9.1 Integrations Table

Third-party integrations.

```sql
-- Integrations: Third-party service integrations
CREATE TABLE integrations (
    id VARCHAR(36) PRIMARY KEY,
    workspace_id VARCHAR(36) NOT NULL,
    
    -- Service info
    service VARCHAR(50) NOT NULL, -- 'stripe', 'hubspot', 'sendgrid', 'facebook', etc.
    service_type ENUM('payment', 'email', 'crm', 'analytics', 'storage', 'other') NOT NULL,
    
    -- Authentication (encrypted)
    api_key_encrypted TEXT,
    api_secret_encrypted TEXT,
    access_token_encrypted TEXT,
    refresh_token_encrypted TEXT,
    token_expires_at TIMESTAMP NULL,
    
    -- OAuth specific
    oauth_state VARCHAR(255),
    oauth_scope TEXT,
    
    -- Configuration
    settings JSON,
    
    -- Status
    status ENUM('active', 'disconnected', 'error', 'expired') DEFAULT 'active',
    last_error TEXT,
    last_error_at TIMESTAMP NULL,
    
    -- Last sync info
    last_synced_at TIMESTAMP NULL,
    sync_status VARCHAR(50),
    
    -- Timestamps
    connected_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    -- Foreign Keys
    FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE,
    
    -- Constraints
    UNIQUE KEY unique_workspace_service (workspace_id, service),
    
    -- Indexes
    INDEX idx_integrations_workspace (workspace_id),
    INDEX idx_integrations_service (service),
    INDEX idx_integrations_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 9.2 Webhooks Table

Incoming and outgoing webhooks.

```sql
-- Webhooks: Webhook configurations
CREATE TABLE webhooks (
    id VARCHAR(36) PRIMARY KEY,
    workspace_id VARCHAR(36) NOT NULL,
    
    -- Basic info
    name VARCHAR(200),
    description TEXT,
    
    -- Direction
    direction ENUM('incoming', 'outgoing') NOT NULL,
    
    -- Outgoing webhooks
    url VARCHAR(500),
    method ENUM('GET', 'POST', 'PUT', 'PATCH', 'DELETE') DEFAULT 'POST',
    headers JSON, -- {Authorization: "Bearer...", ...}
    
    -- Event triggers (outgoing)
    events JSON, -- ['order.created', 'contact.updated']
    
    -- Security
    secret_encrypted TEXT, -- For signature verification
    signature_header VARCHAR(100) DEFAULT 'X-Signature',
    
    -- Incoming webhooks
    webhook_path VARCHAR(200), -- e.g., /webhooks/stripe
    
    -- Filtering
    event_filter JSON, -- {order: {status: ['paid']}}
    
    -- Settings
    retry_policy JSON DEFAULT '{"maxRetries": 3, "backoff": "exponential"}',
    
    -- Status
    status ENUM('active', 'paused', 'failed') DEFAULT 'active',
    last_triggered_at TIMESTAMP NULL,
    last_error_at TIMESTAMP NULL,
    last_error_message TEXT,
    
    -- Statistics
    success_count INT DEFAULT 0,
    fail_count INT DEFAULT 0,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    -- Foreign Keys
    FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE,
    
    -- Indexes
    INDEX idx_webhooks_workspace (workspace_id),
    INDEX idx_webhooks_direction (direction),
    INDEX idx_webhooks_status (status),
    INDEX idx_webhooks_path (webhook_path)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 9.3 Webhook Events Table

Webhook event log.

```sql
-- Webhook Events: Webhook delivery log
CREATE TABLE webhook_events (
    id VARCHAR(36) PRIMARY KEY,
    workspace_id VARCHAR(36) NOT NULL,
    webhook_id VARCHAR(36) NOT NULL,
    
    -- Event info
    event_type VARCHAR(100) NOT NULL, -- The trigger that fired
    resource_type VARCHAR(50), -- 'contact', 'order'
    resource_id VARCHAR(36),
    
    -- Request/Response
    request_body JSON,
    request_headers JSON,
    response_status INT,
    response_body TEXT,
    response_time_ms INT,
    
    -- Retry info
    attempt_number INT DEFAULT 1,
    max_attempts INT DEFAULT 3,
    next_retry_at TIMESTAMP NULL,
    
    -- Status
    status ENUM('pending', 'delivered', 'failed', 'retrying') DEFAULT 'pending',
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP NULL,
    
    -- Foreign Keys
    FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE,
    FOREIGN KEY (webhook_id) REFERENCES webhooks(id) ON DELETE CASCADE,
    
    -- Indexes
    INDEX idx_webhook_events_webhook (webhook_id),
    INDEX idx_webhook_events_status (status),
    INDEX idx_webhook_events_created (created_at),
    INDEX idx_webhook_events_next_retry (next_retry_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

## 10. Supporting Tables

### 10.1 Templates Table

Email, page templates.

```sql
-- Templates: Reusable templates
CREATE TABLE templates (
    id VARCHAR(36) PRIMARY KEY,
    workspace_id VARCHAR(36), -- NULL = system template
    created_by VARCHAR(36),
    
    -- Type
    type ENUM('email', 'page', 'funnel') NOT NULL,
    category VARCHAR(100), -- 'welcome', 'abandoned_cart', 'sales_page'
    
    -- Content
    name VARCHAR(200) NOT NULL,
    description TEXT,
    thumbnail_url VARCHAR(500),
    
    -- Template data
    content_html TEXT,
    content_json JSON, -- For page templates
    
    -- Settings
    settings JSON,
    
    -- Usage
    is_public BOOLEAN DEFAULT FALSE,
    use_count INT DEFAULT 0,
    
    -- AI generation
    ai_generated BOOLEAN DEFAULT FALSE,
    ai_prompt TEXT, -- The prompt used to generate
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    -- Foreign Keys
    FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE,
    FOREIGN KEY (created_by) REFERENCES users(id) ON DELETE SET NULL,
    
    -- Indexes
    INDEX idx_templates_workspace (workspace_id),
    INDEX idx_templates_type (type),
    INDEX idx_templates_category (category),
    INDEX idx_templates_public (is_public)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 10.2 Activity Log Table

Audit trail for all actions.

```sql
-- Activity Log: Audit trail
CREATE TABLE activity_log (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    workspace_id VARCHAR(36) NOT NULL,
    user_id VARCHAR(36),
    
    -- Action details
    action VARCHAR(100) NOT NULL, -- 'funnel.created', 'contact.updated'
    resource_type VARCHAR(50) NOT NULL, -- 'funnel', 'contact'
    resource_id VARCHAR(36),
    
    -- Changes (for updates)
    previous_values JSON,
    new_values JSON,
    
    -- Context
    ip_address VARBINARY(16),
    user_agent TEXT,
    
    -- Timestamps
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- Foreign Keys
    FOREIGN KEY (workspace_id) REFERENCES workspaces(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE SET NULL,
    
    -- Indexes
    INDEX idx_activity_workspace (workspace_id),
    INDEX idx_activity_user (user_id),
    INDEX idx_action (action),
    INDEX idx_activity_resource (resource_type, resource_id),
    INDEX idx_activity_created (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

## 11. Indexes Summary

### 11.1 Recommended Indexes for Common Queries

```sql
-- High-Performance Query Indexes

-- 1. Funnel analytics dashboard
CREATE INDEX idx_funnels_stats ON funnels(workspace_id, status, ai_generated);

-- 2. Contact list with search
CREATE INDEX idx_contacts_search ON contacts(workspace_id, email, status);

-- 3. Orders by contact
CREATE INDEX idx_orders_contact_status ON orders(contact_id, status, created_at);

-- 4. Event aggregation
CREATE INDEX idx_events_aggregation ON analytics_events(workspace_id, event_type, event_time, funnel_id);

-- 5. AI generation history
CREATE INDEX idx_ai_gen_user_type ON ai_generations(workspace_id, user_id, type, status);
```

### 11.2 Partitioning Strategy

```sql
-- Events table partitioning (monthly)
ALTER TABLE analytics_events
PARTITION BY RANGE (YEAR(event_time) * 100 + MONTH(event_time)) (
    PARTITION p202405 VALUES LESS THAN (202406),
    PARTITION p202406 VALUES LESS THAN (202407),
    PARTITION p202407 VALUES LESS THAN (202408),
    PARTITION pfuture VALUES LESS THAN MAXVALUE
);

-- Maintenance: Add new partition monthly
-- DROP old partitions when data expires (retention policy)
```

---

## 12. Data Retention Policies

| Table | Retention Policy | Action |
|-------|-----------------|--------|
| analytics_events | 90 days | Partition drop |
| activity_log | 1 year | Soft delete |
| page_versions | 30 versions | Hard delete older |
| webhook_events | 30 days | Hard delete |
| ai_generations | 2 years | Archive to S3 |
| emails | 2 years | Soft delete |

---

## 13. Appendix

### 13.1 Prisma Schema Reference

See `prisma/schema.prisma` for complete ORM mapping.

### 13.2 Migration Guidelines

1. Always create reversible migrations
2. Test migrations on staging database
3. Add indexes concurrently to avoid locks
4. Use `pt-online-schema-change` for large tables

### 13.3 Connection Pool Settings

```
DB_CONNECTION_LIMIT=20
DB_POOL_TIMEOUT=10
DB_IDLE_TIMEOUT=300
```

---

**Document Approval:**

| Role | Name | Date | Status |
|------|------|------|--------|
| Database Architect | TBD | | Pending |
| Tech Lead | TBD | | Pending |
| Product Manager | TBD | | Pending |
