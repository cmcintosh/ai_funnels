# PRD-003: AI_Funnels Backend API Specification

**Document Version:** 1.0  
**Last Updated:** 2026-05-08  
**Status:** Draft  
**Author:** Product Team  

---

## 1. Overview

This document defines the complete REST API specification for the AI_Funnels backend, built with Node.js and Fastify. The API follows RESTful conventions with JSON responses and JWT-based authentication.

### 1.1 API Standards

```yaml
Base URL:
  Production: https://api.aifunnels.io/v1
  Staging: https://api-staging.aifunnels.io/v1
  Local: http://localhost:3001/v1

Content-Type: application/json

Authentication: Bearer JWT Token
  Header: Authorization: Bearer <token>

Response Format:
  Success (2xx):
    {
      "data": <payload>,
      "meta": {
        "pagination": {...},
        "timestamp": "2026-05-08T12:33:00Z"
      }
    }
  
  Error (4xx, 5xx):
    {
      "error": {
        "code": "ERROR_CODE",
        "message": "Human-readable message",
        "details": {...} // Optional validation errors
      }
    }

Status Codes:
  200: OK (GET, PUT success)
  201: Created (POST success)
  204: No Content (DELETE success)
  400: Bad Request
  401: Unauthorized
  403: Forbidden
  404: Not Found
  409: Conflict
  422: Unprocessable Entity (validation)
  429: Too Many Requests
  500: Internal Server Error
```

### 1.2 Rate Limiting

| Endpoint Type | Limit | Window |
|---------------|-------|--------|
| General API | 1000 | per minute |
| AI Generation | 30 | per minute |
| Webhooks | 100 | per minute |
| Public (unauthenticated) | 60 | per minute |

---

## 2. Authentication API

### 2.1 POST /auth/register

Register a new user.

**Request:**
```json
{
  "email": "user@example.com",
  "firstName": "John",
  "lastName": "Doe",
  "password": "SecurePass123!",
  "workspaceName": "My Business"
}
```

**Response 201:**
```json
{
  "data": {
    "user": {
      "id": "usr_abc123",
      "email": "user@example.com",
      "firstName": "John",
      "lastName": "Doe",
      "emailVerified": false,
      "status": "active",
      "createdAt": "2026-05-08T12:33:00Z"
    },
    "workspace": {
      "id": "ws_def456",
      "name": "My Business",
      "slug": "my-business",
      "plan": "free",
      "createdAt": "2026-05-08T12:33:00Z"
    },
    "tokens": {
      "accessToken": "eyJhbG...",
      "refreshToken": "eyJhbG...",
      "expiresIn": 900
    }
  }
}
```

**Errors:**
- `EMAIL_EXISTS`: Email already registered
- `INVALID_PASSWORD`: Password too weak
- `VALIDATION_ERROR`: Missing required fields

---

### 2.2 POST /auth/login

Authenticate user with credentials.

**Request:**
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "rememberMe": true
}
```

**Response 200:**
```json
{
  "data": {
    "user": {
      "id": "usr_abc123",
      "email": "user@example.com",
      "firstName": "John",
      "lastName": "Doe",
      "emailVerified": true,
      "workspaces": [
        {
          "id": "ws_def456",
          "name": "My Business",
          "role": "owner",
          "plan": "pro"
        }
      ]
    },
    "tokens": {
      "accessToken": "eyJhbG...",
      "refreshToken": "eyJhbG...",
      "expiresIn": 900
    }
  }
}
```

**Errors:**
- `INVALID_CREDENTIALS`: Email or password incorrect
- `ACCOUNT_SUSPENDED`: Account is suspended
- `ACCOUNT_LOCKED`: Too many failed attempts

---

### 2.3 POST /auth/refresh

Refresh access token.

**Request:**
```json
{
  "refreshToken": "eyJhbG..."
}
```

**Response 200:**
```json
{
  "data": {
    "accessToken": "eyJhbG...",
    "refreshToken": "eyJhbG...",
    "expiresIn": 900
  }
}
```

---

### 2.4 POST /auth/logout

Revoke tokens and logout.

**Request:**
```json
{
  "allDevices": false // Logout from all devices
}
```

**Response 204:** No content

---

### 2.5 POST /auth/forgot-password

Request password reset email.

**Request:**
```json
{
  "email": "user@example.com"
}
```

**Response 200:**
```json
{
  "data": {
    "message": "Password reset email sent if account exists"
  }
}
```

---

### 2.6 POST /auth/reset-password

Reset password with token.

**Request:**
```json
{
  "token": "reset_token_from_email",
  "newPassword": "NewSecurePass123!"
}
```

**Response 200:** Success response with new tokens

---

### 2.7 POST /auth/magic-link

Send magic link for passwordless login.

**Request:**
```json
{
  "email": "user@example.com",
  "redirectUrl": "https://app.aifunnels.io/dashboard"
}
```

**Response 200:**
```json
{
  "data": {
    "message": "Magic link sent to email"
  }
}
```

---

### 2.8 GET /auth/me

Get current user profile.

**Response 200:**
```json
{
  "data": {
    "id": "usr_abc123",
    "email": "user@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "avatarUrl": "https://...",
    "timezone": "America/Chicago",
    "locale": "en-US",
    "emailVerified": true,
    "mfaEnabled": false,
    "currentWorkspace": {
      "id": "ws_def456",
      "name": "My Business",
      "role": "owner"
    },
    "workspaces": [{
      "id": "ws_def456",
      "name": "My Business",
      "slug": "my-business",
      "role": "owner",
      "plan": "pro",
      "logoUrl": "https://..."
    }]
  }
}
```

---

## 3. Workspace API

### 3.1 GET /workspaces

List user's workspaces.

**Query Parameters:**
- `include`: String (e.g., "stats,members")

**Response 200:**
```json
{
  "data": [
    {
      "id": "ws_def456",
      "name": "My Business",
      "slug": "my-business",
      "description": "Our main workspace",
      "logoUrl": "https://...",
      "plan": "pro",
      "status": "active",
      "role": "owner",
      "stats": {
        "funnelsCount": 12,
        "contactsCount": 3456,
        "revenueThisMonth": 12500.00
      },
      "createdAt": "2026-05-08T12:33:00Z",
      "updatedAt": "2026-05-08T12:33:00Z"
    }
  ],
  "meta": {
    "total": 1
  }
}
```

---

### 3.2 POST /workspaces

Create new workspace.

**Request:**
```json
{
  "name": "New Workspace",
  "description": "Description here",
  "timezone": "America/Chicago",
  "currency": "USD"
}
```

**Response 201:**
```json
{
  "data": {
    "id": "ws_ghi789",
    "name": "New Workspace",
    "slug": "new-workspace-123",
    "description": "Description here",
    "plan": "free",
    "role": "owner",
    "createdAt": "2026-05-08T12:33:00Z"
  }
}
```

---

### 3.3 GET /workspaces/:id

Get workspace details.

**Response 200:**
```json
{
  "data": {
    "id": "ws_def456",
    "name": "My Business",
    "slug": "my-business",
    "description": "...",
    "logoUrl": "...",
    "primaryColor": "#3B82F6",
    "plan": "pro",
    "planExpiresAt": "2026-12-31T23:59:59Z",
    "limits": {
      "contacts": 10000,
      "funnels": 50,
      "emails": 100000,
      "aiGenerations": 500
    },
    "usage": {
      "contacts": 3456,
      "funnels": 12,
      "emails": 23456,
      "aiGenerationsUsed": 143
    },
    "integrations": ["stripe", "sendgrid"],
    "createdAt": "2026-05-08T12:33:00Z"
  }
}
```

---

### 3.4 PATCH /workspaces/:id

Update workspace settings.

**Request:**
```json
{
  "name": "Updated Name",
  "primaryColor": "#10B981",
  "timezone": "America/New_York",
  "settings": {
    "defaultEmailFromName": "My Business Team",
    "defaultEmailFromAddress": "team@mybusiness.com"
  }
}
```

**Response 200:** Updated workspace

---

### 3.5 DELETE /workspaces/:id

Delete workspace and all associated data.

**Response 204:** No content

---

### 3.6 GET /workspaces/:id/members

List workspace members.

**Response 200:**
```json
{
  "data": [
    {
      "id": "mem_jkl012",
      "user": {
        "id": "usr_abc123",
        "email": "owner@example.com",
        "firstName": "John",
        "lastName": "Owner",
        "avatarUrl": "https://..."
      },
      "role": "owner",
      "status": "active",
      "joinedAt": "2026-05-08T12:33:00Z"
    }
  ]
}
```

---

### 3.7 POST /workspaces/:id/members

Invite member to workspace.

**Request:**
```json
{
  "email": "newmember@example.com",
  "role": "editor", // owner, admin, editor, viewer
  "sendInvite": true
}
```

**Response 201:**
```json
{
  "data": {
    "id": "mem_mno345",
    "role": "editor",
    "status": "pending",
    "inviteSentAt": "2026-05-08T12:33:00Z"
  }
}
```

---

### 3.8 PATCH /workspaces/:id/members/:memberId

Update member role.

**Request:**
```json
{
  "role": "admin"
}
```

---

### 3.9 DELETE /workspaces/:id/members/:memberId

Remove member from workspace.

**Response 204:** No content

---

## 4. Funnel API

### 4.1 GET /workspaces/:workspaceId/funnels

List funnels with filtering and pagination.

**Query Parameters:**
- `status`: draft, testing, published, archived
- `category`: landing, sales, webinar, membership, booking
- `aiGenerated`: boolean
- `search`: string (name search)
- `sort`: createdAt, updatedAt, name, conversionRate
- `direction`: asc, desc
- `page`: number (default: 1)
- `limit`: number (default: 20, max: 100)
- `include`: pages, stats, experiments

**Response 200:**
```json
{
  "data": [
    {
      "id": "fnl_pqr678",
      "name": "Summer Sale Funnel",
      "slug": "summer-sale",
      "category": "sales",
      "goal": "sales",
      "status": "published",
      "industry": "ecommerce",
      "totalVisitors": 5234,
      "totalConversions": 312,
      "conversionRate": 5.96,
      "revenueGenerated": 15600.00,
      "aiGenerated": true,
      "aiGenerationId": "ai_abc123",
      "publishedAt": "2026-05-01T10:00:00Z",
      "stats": {
        "visitorsToday": 145,
        "conversionsToday": 12,
        "revenueToday": 456.00
      },
      "pages": [
        {"id": "pag_stu901", "name": "Sales Page", "slug": "sales"},
        {"id": "pag_vwx234", "name": "Checkout", "slug": "checkout"}
      ],
      "createdAt": "2026-05-01T10:00:00Z",
      "updatedAt": "2026-05-08T12:33:00Z"
    }
  ],
  "meta": {
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 12,
      "pages": 1
    }
  }
}
```

---

### 4.2 POST /workspaces/:workspaceId/funnels

Create new funnel.

**Request:**
```json
{
  "name": "Webinar Registration",
  "slug": "webinar-registration",
  "description": "Funnel for webinar signups",
  "category": "webinar",
  "goal": "webinar_registrations",
  "industry": "education",
  "metaTitle": "Webinar Registration | My Business",
  "metaDescription": "Join our free webinar...",
  "settings": {
    "enableAnalytics": true,
    "trackUTM": true,
    "redirectAfterConversion": "/thank-you"
  }
}
```

**Response 201:** Full funnel object

---

### 4.3 GET /workspaces/:workspaceId/funnels/:id

Get funnel details.

**Query Parameters:**
- `include`: pages, experiments, integrations, stats

**Response 200:**
```json
{
  "data": {
    "id": "fnl_pqr678",
    "workspaceId": "ws_def456",
    "name": "Summer Sale Funnel",
    "slug": "summer-sale",
    "description": "...",
    "category": "sales",
    "goal": "sales",
    "industry": "ecommerce",
    "status": "published",
    "metaTitle": "Summer Sale | My Business",
    "metaDescription": "Get 50% off...",
    "metaImageUrl": "https://...",
    "customDomain": null,
    "subdomain": "summer-sale",
    "totalVisitors": 5234,
    "totalConversions": 312,
    "conversionRate": 5.96,
    "revenueGenerated": 15600.00,
    "aiGenerated": true,
    "aiGenerationId": "ai_abc123",
    "publishedAt": "2026-05-01T10:00:00Z",
    "pages": [
      {
        "id": "pag_stu901",
        "name": "Sales Page",
        "slug": "sales",
        "type": "sales",
        "stepNumber": 1,
        "status": "published",
        "viewsCount": 5234,
        "conversionRate": 15.2
      },
      {
        "id": "pag_vwx234",
        "name": "Checkout",
        "slug": "checkout",
        "type": "checkout",
        "stepNumber": 2,
        "status": "published",
        "viewsCount": 796,
        "conversionRate": 39.2
      }
    ],
    "experiments": [{
      "id": "exp_yza567",
      "name": "Headline Test",
      "status": "running",
      "controlPageId": "pag_stu901"
    }],
    "settings": {...},
    "createdAt": "2026-05-01T10:00:00Z",
    "updatedAt": "2026-05-08T12:33:00Z"
  }
}
```

---

### 4.4 PATCH /workspaces/:workspaceId/funnels/:id

Update funnel.

**Request:**
```json
{
  "name": "Updated Funnel Name",
  "metaTitle": "Updated Title",
  "settings": {
    "enableAnalytics": true
  }
}
```

---

### 4.5 DELETE /workspaces/:workspaceId/funnels/:id

Delete funnel (soft delete).

**Response 204:** No content

---

### 4.6 POST /workspaces/:workspaceId/funnels/:id/clone

Clone funnel with all pages.

**Request:**
```json
{
  "name": "Copy of Summer Sale",
  "slug": "summer-sale-copy"
}
```

**Response 201:** New funnel object

---

### 4.7 POST /workspaces/:workspaceId/funnels/:id/publish

Publish funnel (make all pages public).

**Response 200:**
```json
{
  "data": {
    "status": "published",
    "publishedAt": "2026-05-08T12:33:00Z",
    "publicUrl": "https://mysite.aifunnels.io/f/summer-sale"
  }
}
```

---

### 4.8 POST /workspaces/:workspaceId/funnels/:id/unpublish

Unpublish funnel.

**Response 200:**
```json
{
  "data": {
    "status": "draft",
    "publishedAt": null
  }
}
```

---

### 4.9 POST /workspaces/:workspaceId/funnels/:id/archive

Archive funnel.

**Response 200:**
```json
{
  "data": {
    "status": "archived",
    "archivedAt": "2026-05-08T12:33:00Z"
  }
}
```

---

### 4.10 GET /workspaces/:workspaceId/funnels/:id/stats

Get funnel statistics.

**Query Parameters:**
- `startDate`: ISO date
- `endDate`: ISO date
- `granularity`: day, week, month

**Response 200:**
```json
{
  "data": {
    "summary": {
      "visitors": 5234,
      "uniqueVisitors": 4891,
      "conversions": 312,
      "conversionRate": 5.96,
      "revenue": 15600.00,
      "averageOrderValue": 50.00,
      "costPerAcquisition": 12.50
    },
    "byPage": [
      {
        "pageId": "pag_stu901",
        "pageName": "Sales Page",
        "visitors": 5234,
        "conversions": 796,
        "conversionRate": 15.2,
        "dropOffRate": 84.8
      }
    ],
    "overTime": [
      {
        "date": "2026-05-01",
        "visitors": 234,
        "conversions": 18,
        "revenue": 892.00
      }
    ],
    "bySource": [
      {
        "source": "google",
        "visitors": 1500,
        "conversions": 112,
        "conversionRate": 7.47
      }
    ],
    "byDevice": [
      {
        "device": "mobile",
        "visitors": 3200,
        "conversions": 145,
        "conversionRate": 4.53
      },
      {
        "device": "desktop",
        "visitors": 2034,
        "conversions": 167,
        "conversionRate": 8.21
      }
    ]
  }
}
```

---

## 5. Page Builder API

### 5.1 GET /workspaces/:workspaceId/funnels/:funnelId/pages

List pages in funnel.

**Response 200:** Array of page objects

---

### 5.2 POST /workspaces/:workspaceId/funnels/:funnelId/pages

Create new page.

**Request:**
```json
{
  "name": "Thank You Page",
  "slug": "thank-you",
  "type": "thank_you",
  "title": "Thank You for Your Purchase!",
  "stepNumber": 3,
  "content": {
    "elements": [],
    "rootLayout": "single-column"
  },
  "fonts": [
    {"family": "Inter", "weights": ["400", "600", "700"]}
  ],
  "colors": {
    "primary": "#3B82F6",
    "background": "#FFFFFF"
  },
  "metaTitle": "Thank You | My Business",
  "metaDescription": "..."
}
```

**Response 201:** Page object with `id`

---

### 5.3 GET /workspaces/:workspaceId/pages/:pageId

Get page details (builder mode).

**Response 200:**
```json
{
  "data": {
    "id": "pag_stu901",
    "funnelId": "fnl_pqr678",
    "name": "Sales Page",
    "slug": "sales",
    "type": "sales",
    "title": "Summer Sale - 50% Off",
    "stepNumber": 1,
    "content": {
      "elements": [
        {
          "id": "elm_abc123",
          "type": "section",
          "styles": {"padding": "60px 20px"},
          "children": [
            {
              "id": "elm_def456",
              "type": "heading",
              "content": {"text": "Summer Sale!", "level": 1},
              "styles": {"color": "#1F2937", "fontSize": "48px"}
            }
          ]
        }
      ]
    },
    "fonts": [...],
    "colors": {...},
    "globalCss": "",
    "settings": {
      "hideHeader": false,
      "hideFooter": false,
      "passwordProtected": false
    },
    "metaTitle": "...",
    "metaDescription": "...",
    "status": "published",
    "aiGenerated": false,
    "versions": [
      {"id": "ver_ghi789", "versionNumber": 1, "createdAt": "..."}
    ],
    "createdAt": "...",
    "updatedAt": "..."
  }
}
```

---

### 5.4 PATCH /workspaces/:workspaceId/pages/:pageId

Update page.

**Request:** (Full or partial update)
```json
{
  "name": "Updated Name",
  "content": {...}, // Full content tree
  "fonts": [...],
  "colors": {...}
}
```

---

### 5.5 PUT /workspaces/:workspaceId/pages/:pageId/content

Update only page content (optimized for builder auto-save).

**Request:**
```json
{
  "elements": [...],
  "fonts": [...],
  "colors": {...},
  "globalCss": ""
}
```

**Response 200:**
```json
{
  "data": {
    "id": "pag_stu901",
    "updatedAt": "2026-05-08T12:33:00Z",
    "saved": true
  }
}
```

---

### 5.6 DELETE /workspaces/:workspaceId/pages/:pageId

Delete page.

**Response 204:** No content

---

### 5.7 POST /workspaces/:workspaceId/pages/:pageId/elements

Add element to page.

**Request:**
```json
{
  "type": "button",
  "parentId": "elm_abc123",
  "sortOrder": 2,
  "content": {
    "text": "Buy Now",
    "url": "#checkout"
  },
  "styles": {
    "backgroundColor": "#3B82F6",
    "color": "#FFFFFF",
    "padding": "16px 32px",
    "borderRadius": "8px"
  },
  "actions": [
    {"event": "click", "action": "navigate", "target": "#checkout"}
  ]
}
```

**Response 201:**
```json
{
  "data": {
    "id": "elm_jkl012",
    "type": "button",
    "parentId": "elm_abc123",
    "sortOrder": 2,
    "content": {...},
    "styles": {...}
  }
}
```

---

### 5.8 PATCH /workspaces/:workspaceId/elements/:elementId

Update element.

**Request:**
```json
{
  "content": {"text": "Get Started Now"},
  "styles": {"backgroundColor": "#10B981"}
}
```

---

### 5.9 DELETE /workspaces/:workspaceId/elements/:elementId

Delete element.

---

### 5.10 POST /workspaces/:workspaceId/pages/:pageId/versions

Save page version.

**Request:**
```json
{
  "name": "Before redesign",
  "notes": "Saved before major update"
}
```

**Response 201:**
```json
{
  "data": {
    "id": "ver_mno345",
    "versionNumber": 2,
    "name": "Before redesign",
    "createdAt": "2026-05-08T12:33:00Z"
  }
}
```

---

### 5.11 POST /workspaces/:workspaceId/pages/:pageId/versions/:versionId/restore

Restore page from version.

**Response 200:**
```json
{
  "data": {
    "message": "Page restored to version 2",
    "restoredFrom": "ver_mno345"
  }
}
```

---

### 5.12 POST /workspaces/:workspaceId/pages/:pageId/preview

Generate preview URL for page.

**Response 200:**
```json
{
  "data": {
    "previewUrl": "https://preview.aifunnels.io/p/pag_stu901?token=xyz123",
    "expiresAt": "2026-05-08T13:33:00Z"
  }
}
```

---

## 6. AI Generation API

### 6.1 POST /workspaces/:workspaceId/ai/generate-funnel

Generate complete funnel from description.

**Request:**
```json
{
  "prompt": "Create a high-converting sales funnel for an online fitness coaching program targeting busy professionals who want to lose weight. The program offers 12-week transformation with weekly video calls and custom meal plans.",
  "context": {
    "industry": "fitness",
    "targetAudience": "busy professionals",
    "tone": "motivational yet professional",
    "goal": "sales",
    "pricePoint": "premium"
  },
  "options": {
    "includePages": ["optin", "sales", "checkout", "upsell", "thank_you"],
    "generateImages": true,
    "style": "modern-minimal"
  }
}
```

**Response 202 (Accepted):**
```json
{
  "data": {
    "jobId": "ai_gen_stu901",
    "status": "queued",
    "message": "Funnel generation started",
    "estimatedDuration": 45
  }
}
```

---

### 6.2 POST /workspaces/:workspaceId/ai/generate-copy

Generate copy for specific elements.

**Request:**
```json
{
  "pageId": "pag_vwx234",
  "targetElements": ["elm_abc123", "elm_def456"], // Optional: specific elements
  "type": "headline", // headline, cta, body, testimonial, email
  "context": {
    "productName": "FitPro Coaching",
    "productDescription": "12-week transformation program",
    "benefits": ["Weight loss", "Increased energy", "Better habits"],
    "targetAudience": "busy professionals 30-50",
    "tone": "motivational",
    "wordCount": 10
  },
  "variations": 3
}
```

**Response 202:**
```json
{
  "data": {
    "jobId": "ai_gen_vwx234",
    "status": "queued",
    "estimatedDuration": 15
  }
}
```

---

### 6.3 POST /workspaces/:workspaceId/ai/optimize

AI optimization suggestions.

**Request:**
```json
{
  "pageId": "pag_vwx234",
  "optimizationType": "conversion", // conversion, seo, readability, accessibility
  "priority": "high"
}
```

**Response 200:**
```json
{
  "data": {
    "suggestions": [
      {
        "id": "sug_abc123",
        "type": "headline",
        "targetElementId": "elm_def456",
        "currentValue": "Get Started",
        "suggestedValue": "Start Your Transformation Today",
        "reason": "More specific CTA with emotional trigger",
        "expectedImpact": "+15% click-through rate",
        "confidence": 0.87
      },
      {
        "id": "sug_def456",
        "type": "color",
        "targetElementId": "elm_jkl012",
        "currentValue": "#3B82F6",
        "suggestedValue": "#DC2626",
        "reason": "Red creates urgency for limited-time offers",
        "expectedImpact": "+8% conversion rate",
        "confidence": 0.72
      }
    ],
    "overallScore": 78,
    "summary": "3 high-impact optimizations identified"
  }
}
```

---

### 6.4 POST /workspaces/:workspaceId/ai/apply-suggestion

Apply AI suggestion to page.

**Request:**
```json
{
  "suggestionId": "sug_abc123",
  "pageId": "pag_vwx234",
  "createVersion": true
}
```

**Response 200:**
```json
{
  "data": {
    "applied": true,
    "versionId": "ver_yza567", // If createVersion=true
    "elementUpdated": {...}
  }
}
```

---

### 6.5 GET /workspaces/:workspaceId/ai/jobs

List AI generation jobs.

**Query Parameters:**
- `status`: queued, processing, completed, failed
- `type`: funnel, copy, image, layout

**Response 200:**
```json
{
  "data": [
    {
      "id": "ai_gen_stu901",
      "type": "funnel",
      "status": "completed",
      "prompt": "Create a sales funnel...",
      "resultFunnelId": "fnl_pqr678",
      "model": "gpt-4o",
      "tokensUsed": 2489,
      "costUsd": 0.12,
      "progress": 100,
      "createdAt": "2026-05-08T12:00:00Z",
      "startedAt": "2026-05-08T12:00:05Z",
      "completedAt": "2026-05-08T12:00:42Z"
    }
  ]
}
```

---

### 6.6 GET /workspaces/:workspaceId/ai/jobs/:jobId

Get specific job status with progress.

**Response 200:**
```json
{
  "data": {
    "id": "ai_gen_stu901",
    "type": "funnel",
    "status": "processing",
    "progress": 65,
    "currentStep": "Generating checkout page...",
    "result": {
      // Partial results available as generation progresses
      "funnelId": "fnl_pqr678",
      "pagesGenerated": 3,
      "pagesTotal": 5,
      "previewUrl": "https://preview.aifunnels.io/temp/fnl_pqr678"
    },
    "createdAt": "2026-05-08T12:00:00Z",
    "startedAt": "2026-05-08T12:00:05Z"
  }
}
```

---

### 6.7 POST /workspaces/:workspaceId/ai/generate-email

Generate email for campaign.

**Request:**
```json
{
  "campaignId": "cmp_abc123",
  "type": "welcome", // welcome, abandoned_cart, nurture, sales
  "context": {
    "subjectLine": "optional starting subject",
    "keyPoints": ["Welcome message", "Next steps", "Bonus resource"],
    "tone": "friendly-professional",
    "length": "medium"
  }
}
```

**Response 202:** Job created

---

### 6.8 POST /workspaces/:workspaceId/ai/suggest-tests

AI Suggested A/B Tests.

**Request:**
```json
{
  "funnelId": "fnl_pqr678",
  "focusArea": "conversion", // conversion, engagement, seo
  "maxSuggestions": 5
}
```

**Response 200:**
```json
{
  "data": {
    "suggestions": [
      {
        "id": "test_abc123",
        "elementType": "headline",
        "pageId": "pag_stu901",
        "hypothesis": "Adding specific numbers increases credibility",
        "priority": "high",
        "current": "Join Our Program",
        "variants": [
          "Join 1,247 Professionals Using Our Program",
          "Join 1,000+ Professionals Already Transformed"
        ],
        "expectedImpact": "+12-18% conversion",
        "effort": "low",
        "reasoning": "Social proof with specific numbers outperforms vague claims"
      }
    ]
  }
}
```

---

## 7. Contacts API

### 7.1 GET /workspaces/:workspaceId/contacts

List contacts with filtering.

**Query Parameters:**
- `search`: string (name, email search)
- `status`: new, contacted, qualified, converted, churned
- `tags`: comma-separated tags
- `leadSource`: google, facebook, organic, etc.
- `dateFrom`: ISO date
- `dateTo`: ISO date
- `sort`: createdAt, updatedAt, lastActivityAt, leadScore
- `segmentId`: filter by segment

**Response 200:** Array of contacts

---

### 7.2 POST /workspaces/:workspaceId/contacts

Create or update contact.

**Request:**
```json
{
  "email": "contact@example.com",
  "firstName": "Jane",
  "lastName": "Smith",
  "phone": "+1-555-1234",
  "company": "ACME Corp",
  "jobTitle": "Marketing Director",
  "tags": ["vip", "newsletter"],
  "leadSource": "facebook",
  "customFields": {
    "industry": "SaaS",
    "companySize": "50-200"
  },
  "funnelId": "fnl_pqr678", // Track entry funnel
  "pageId": "pag_stu901"
}
```

**Response 201/200:** Contact object

---

### 7.3 GET /workspaces/:workspaceId/contacts/:id

Get contact details.

**Response 200:**
```json
{
  "data": {
    "id": "con_abc123",
    "email": "contact@example.com",
    "firstName": "Jane",
    "lastName": "Smith",
    "leadScore": 85,
    "leadStatus": "qualified",
    "tags": ["vip"],
    "customFields": {...},
    "activityHistory": [
      {
        "type": "page_view",
        "funnelId": "fnl_pqr678",
        "pageId": "pag_stu901",
        "timestamp": "2026-05-08T12:00:00Z"
      },
      {
        "type": "order",
        "orderId": "ord_def456",
        "amount": 997.00,
        "timestamp": "2026-05-08T12:30:00Z"
      }
    ],
    "funnelHistory": [...],
    "orders": [...],
    "predictions": {
      "churnRisk": 0.12,
      "ltv": 2897.00,
      "nextPurchaseProbability": 0.67
    }
  }
}
```

---

### 7.4 PATCH /workspaces/:workspaceId/contacts/:id

Update contact.

---

### 7.5 DELETE /workspaces/:workspaceId/contacts/:id

Delete contact.

---

### 7.6 POST /workspaces/:workspaceId/contacts/:id/tags

Add tags to contact.

**Request:**
```json
{
  "tags": ["new-tag", "another-tag"]
}
```

---

### 7.7 DELETE /workspaces/:workspaceId/contacts/:id/tags/:tag

Remove tag from contact.

---

### 7.8 POST /workspaces/:workspaceId/contacts/import

Bulk import contacts.

**Request:**
```json
{
  "fileUrl": "https://.../contacts.csv",
  "fileFormat": "csv", // csv, xlsx
  "mapping": {
    "email": "Email",
    "firstName": "First Name",
    "lastName": "Last Name"
  },
  "tags": ["imported-2026-05"],
  "listId": "lst_abc123"
}
```

**Response 202:**
```json
{
  "data": {
    "jobId": "imp_xyz789",
    "status": "processing",
    "totalRows": 5000
  }
}
```

---

### 7.9 GET /workspaces/:workspaceId/contacts/:id/predictions

Get AI predictions for contact.

**Response 200:**
```json
{
  "data": {
    "contactId": "con_abc123",
    "predictions": [
      {
        "type": "churn",
        "score": 12.5,
        "probability": 0.125,
        "confidence": "high",
        "factors": [
          {"feature": "email_engagement", "weight": 0.45, "value": "high"},
          {"feature": "days_since_last_purchase", "weight": 0.30, "value": 15}
        ]
      },
      {
        "type": "ltv",
        "predictedValue": 2897.00,
        "confidence": "medium",
        "expectedTimeframe": "12_months"
      }
    ]
  }
}
```

---

## 8. Campaigns API

### 8.1 GET /workspaces/:workspaceId/campaigns

List campaigns.

---

### 8.2 POST /workspaces/:workspaceId/campaigns

Create campaign.

**Request:**
```json
{
  "name": "Welcome Series",
  "subject": "Welcome to My Business!",
  "preheader": "Your journey starts now...",
  "fromName": "My Business Team",
  "fromEmail": "team@mybusiness.com",
  "contentHtml": "<html>...</html>",
  "templateId": "tmp_abc123",
  "segmentIds": ["seg_def456"],
  "excludedSegmentIds": ["seg_unsubscribed"],
  "settings": {
    "trackOpens": true,
    "trackClicks": true,
    "googleAnalytics": true
  }
}
```

---

### 8.3 GET /workspaces/:workspaceId/campaigns/:id

Get campaign details with stats.

---

### 8.4 PATCH /workspaces/:workspaceId/campaigns/:id

Update campaign.

---

### 8.5 POST /workspaces/:workspaceId/campaigns/:id/send

Send campaign immediately.

**Response 202:**
```json
{
  "data": {
    "status": "sending",
    "estimatedCompletion": "2026-05-08T12:35:00Z",
    "recipientCount": 3456
  }
}
```

---

### 8.6 POST /workspaces/:workspaceId/campaigns/:id/schedule

Schedule campaign.

**Request:**
```json
{
  "sendAt": "2026-05-10T09:00:00Z",
  "timezone": "America/Chicago",
  "sendTimeOptimization": true // AI optimizes send time per recipient
}
```

---

### 8.7 POST /workspaces/:workspaceId/campaigns/:id/pause

Pause scheduled/sending campaign.

---

### 8.8 POST /workspaces/:workspaceId/campaigns/:id/ai-generate

Generate campaign content with AI.

See AI Generation API section.

---

## 9. Orders API

### 9.1 GET /workspaces/:workspaceId/orders

List orders.

**Query Parameters:**
- `status`: pending, paid, fulfilled, refunded, cancelled
- `contactId`: filter by contact
- `funnelId`: filter by source funnel
- `dateFrom`, `dateTo`: date range

**Response 200:** Array of orders

---

### 9.2 GET /workspaces/:workspaceId/orders/:id

Get order details.

**Response 200:**
```json
{
  "data": {
    "id": "ord_abc123",
    "orderNumber": "AF-2024-0156",
    "contactId": "con_def456",
    "funnelId": "fnl_pqr678",
    "status": "paid",
    "fulfillmentStatus": "unfulfilled",
    
    "items": [
      {
        "id": "oi_xyz789",
        "productId": "prd_ghi012",
        "productName": "Premium Course",
        "quantity": 1,
        "unitPrice": 997.00,
        "totalPrice": 997.00
      },
      {
        "id": "oi_jkl345",
        "productId": "prd_mno678",
        "productName": "VIP Upsell",
        "quantity": 1,
        "unitPrice": 297.00,
        "totalPrice": 297.00,
        "isUpsell": true
      }
    ],
    
    "subtotal": 1294.00,
    "taxAmount": 97.05,
    "discountAmount": 0.00,
    "totalAmount": 1391.05,
    
    "customer": {
      "email": "customer@example.com",
      "firstName": "John",
      "lastName": "Doe"
    },
    "billingAddress": {...},
    "shippingAddress": {...},
    
    "paymentProvider": "stripe",
    "paymentIntentId": "pi_1234567890",
    
    "createdAt": "2026-05-08T10:00:00Z",
    "paidAt": "2026-05-08T10:05:00Z"
  }
}
```

---

### 9.3 POST /workspaces/:workspaceId/orders/:id/refund

Process refund.

**Request:**
```json
{
  "amount": 997.00, // Full or partial
  "reason": "Customer request",
  "notifyCustomer": true
}
```

---

### 9.4 POST /workspaces/:workspaceId/orders/:id/fulfill

Mark order as fulfilled.

**Request:**
```json
{
  "trackingNumber": "1Z999AA10123456784",
  "carrier": "ups",
  "notifyCustomer": true
}
```

---

## 10. Payment Processing API

### 10.1 POST /public/checkout/intent

Create payment intent (public endpoint).

**Request:**
```json
{
  "funnelId": "fnl_pqr678",
  "pageId": "pag_vwx234",
  "items": [
    {"productId": "prd_ghi012", "quantity": 1}
  ],
  "customer": {
    "email": "customer@example.com",
    "firstName": "John",
    "lastName": "Doe"
  },
  "billingAddress": {...},
  "couponCode": "SUMMER50",
  "utm": {
    "source": "facebook",
    "campaign": "summer2024"
  }
}
```

**Response 200:**
```json
{
  "data": {
    "clientSecret": "pi_1234567890_secret_abcdef",
    "orderId": "ord_abc123",
    "orderNumber": "AF-2024-0156",
    "amount": 1391.05,
    "currency": "USD",
    "paymentMethods": ["card", "paypal"]
  }
}
```

---

### 10.2 POST /public/checkout/confirm

Confirm payment completion.

**Request:**
```json
{
  "orderId": "ord_abc123",
  "paymentIntentId": "pi_1234567890"
}
```

**Response 200:**
```json
{
  "data": {
    "status": "succeeded",
    "orderId": "ord_abc123",
    "redirectUrl": "https://mysite.aifunnels.io/f/summer-sale/thank-you?order=AF-2024-0156",
    "upsell": {
      "available": true,
      "productId": "prd_mno678",
      "price": 297.00
    }
  }
}
```

---

### 10.3 POST /workspaces/:workspaceId/products

Create product.

**Request:**
```json
{
  "name": "Premium Course",
  "slug": "premium-course",
  "description": "Complete premium course...",
  "price": 997.00,
  "compareAtPrice": 1497.00,
  "currency": "USD",
  "type": "one_time", // one_time, subscription, digital
  "imageUrl": "https://...",
  "settings": {
    "enableCoupons": true,
    "checkoutButtonText": "Enroll Now"
  }
}
```

---

### 10.4 GET /workspaces/:workspaceId/products

List products.

---

### 10.5 PATCH /workspaces/:workspaceId/products/:id

Update product.

---

## 11. Webhook API

### 11.1 GET /workspaces/:workspaceId/webhooks

List webhooks.

---

### 11.2 POST /workspaces/:workspaceId/webhooks

Create webhook.

**Request:**
```json
{
  "name": "CRM Sync",
  "url": "https://hooks.zapier.com/hooks/catch/...",
  "direction": "outgoing",
  "events": ["contact.created", "contact.updated", "order.paid"],
  "headers": {
    "Authorization": "Bearer token123"
  },
  "secret": "whsec_1234567890", // For signature verification
  "retryPolicy": {
    "maxRetries": 5,
    "backoff": "exponential"
  }
}
```

---

### 11.3 PATCH /workspaces/:workspaceId/webhooks/:id

Update webhook.

---

### 11.4 DELETE /workspaces/:workspaceId/webhooks/:id

Delete webhook.

---

### 11.5 POST /workspaces/:workspaceId/webhooks/:id/test

Send test webhook.

**Response 200:**
```json
{
  "data": {
    "success": true,
    "statusCode": 200,
    "responseTime": 245,
    "responseBody": "OK"
  }
}
```

---

### 11.6 POST /webhooks/incoming/:webhookPath

Incoming webhook endpoint (public).

Example: `/webhooks/incoming/stripe`

**Response 200:** Acknowledgment

---

### 11.7 GET /workspaces/:workspaceId/webhooks/:id/events

Get webhook event log.

**Response 200:**
```json
{
  "data": [
    {
      "id": "whe_abc123",
      "eventType": "contact.created",
      "status": "delivered",
      "attempts": 1,
      "responseStatus": 200,
      "responseTimeMs": 245,
      "createdAt": "2026-05-08T12:33:00Z"
    },
    {
      "id": "whe_def456",
      "eventType": "order.paid",
      "status": "failed",
      "attempts": 3,
      "lastError": "Connection timeout",
      "nextRetryAt": "2026-05-08T12:38:00Z",
      "createdAt": "2026-05-08T12:33:00Z"
    }
  ]
}
```

---

## 12. Experiments API

### 12.1 GET /workspaces/:workspaceId/experiments

List A/B tests.

---

### 12.2 POST /workspaces/:workspaceId/experiments

Create experiment.

**Request:**
```json
{
  "name": "Headline Test",
  "funnelId": "fnl_pqr678",
  "hypothesis": "Adding specific numbers will increase conversion",
  "controlPageId": "pag_stu901",
  "variantPageIds": ["pag_yza567"],
  "trafficSplit": {"control": 50, "variant": 50},
  "primaryGoal": "conversion",
  "minSampleSize": 100,
  "startDate": "2026-05-08T12:00:00Z"
}
```

---

### 12.3 GET /workspaces/:workspaceId/experiments/:id

Get experiment details with results.

**Response 200:**
```json
{
  "data": {
    "id": "exp_yza567",
    "name": "Headline Test",
    "status": "running",
    "hypothesis": "Adding specific numbers...",
    "control": {
      "pageId": "pag_stu901",
      "visitors": 1523,
      "conversions": 98,
      "conversionRate": 6.43
    },
    "variants": [
      {
        "pageId": "pag_yza567",
        "name": "Variant A",
        "visitors": 1521,
        "conversions": 142,
        "conversionRate": 9.34,
        "improvement": 45.2
      }
    ],
    "winner": {
      "pageId": "pag_yza567",
      "confidence": 0.98,
      "significant": true
    },
    "recommendedAction": "promote_variant",
    "aiInsights": "45% improvement detected with 98% confidence"
  }
}
```

---

### 12.4 POST /workspaces/:workspaceId/experiments/:id/start

Start experiment.

---

### 12.5 POST /workspaces/:workspaceId/experiments/:id/pause

Pause experiment.

---

### 12.6 POST /workspaces/:workspaceId/experiments/:id/promote

Promote winning variant to control.

**Response 200:**
```json
{
  "data": {
    "message": "Variant promoted to control",
    "newControlPageId": "pag_yza567",
    "experimentStatus": "completed"
  }
}
```

---

## 13. Analytics API

### 13.1 GET /workspaces/:workspaceId/analytics/dashboard

Get dashboard analytics.

**Query Parameters:**
- `period`: 7d, 30d, 90d, 1y, custom

**Response 200:**
```json
{
  "data": {
    "summary": {
      "revenue": {
        "value": 125000.00,
        "change": 15.2,
        "changeType": "increase"
      },
      "conversions": {
        "value": 1250,
        "change": 8.5,
        "changeType": "increase"
      },
      "contacts": {
        "value": 5678,
        "change": 23.1,
        "changeType": "increase"
      },
      "avgConversionRate": {
        "value": 5.8,
        "change": 1.2,
        "changeType": "increase"
      }
    },
    "charts": {
      "revenueOverTime": [...],
      "conversionsByFunnel": [...],
      "trafficBySource": [...]
    },
    "predictions": {
      "forecast30DayRevenue": 145000.00,
      "confidence": 0.85
    }
  }
}
```

---

### 13.2 GET /workspaces/:workspaceId/analytics/funnels/:funnelId/heatmap

Get click heatmap data.

---

### 13.3 GET /workspaces/:workspaceId/analytics/predictions

Get predictive analytics.

---

## 14. WebSocket Events

Real-time events via WebSocket (Socket.io).

### Connection
```javascript
const socket = io('wss://api.aifunnels.io', {
  auth: { token: 'jwt_token' }
});

socket.emit('workspace:join', { workspaceId: 'ws_def456' });
```

### Events

**AI Generation Progress:**
```javascript
socket.on('ai:generation:progress', (data) => {
  // {
  //   jobId: 'ai_gen_stu901',
  //   progress: 65,
  //   step: 'Generating checkout page...',
  //   message: 'Creating payment form...'
  // }
});

socket.on('ai:generation:completed', (data) => {
  // { jobId, result: {...} }
});
```

**Builder Collaboration:**
```javascript
socket.on('builder:cursor', (data) => {
  // { userId, userName, pageId, position: {x, y} }
});

socket.on('builder:changes', (data) => {
  // { pageId, changes: [...] }
});
```

**Real-time Analytics:**
```javascript
socket.on('analytics:live', (data) => {
  // { funnelId, visitors: 123, conversions: 12 }
});
```

---

## Appendix: Error Codes

| Code | Description | HTTP Status |
|------|-------------|-------------|
| `UNAUTHORIZED` | Invalid or expired token | 401 |
| `FORBIDDEN` | Insufficient permissions | 403 |
| `NOT_FOUND` | Resource not found | 404 |
| `VALIDATION_ERROR` | Request validation failed | 422 |
| `RATE_LIMITED` | Too many requests | 429 |
| `EMAIL_EXISTS` | Email already registered | 409 |
| `WORKSPACE_SLUG_EXISTS` | Slug already taken | 409 |
| `PAYMENT_FAILED` | Payment processing error | 402 |
| `AI_GENERATION_FAILED` | AI generation error | 500 |
| `WEBHOOK_DELIVERY_FAILED` | Webhook delivery error | 502 |

---

**Document Approval:**

| Role | Name | Date | Status |
|------|------|------|--------|
| API Lead | TBD | | Pending |
| Backend Lead | TBD | | Pending |
| Product Manager | TBD | | Pending |
