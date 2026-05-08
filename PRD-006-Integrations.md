# PRD-006: AI_Funnels Integrations

**Document Version:** 1.0  
**Last Updated:** 2026-05-08  
**Status:** Draft  
**Author:** Product Team  

---

## 1. Overview

This document specifies all third-party integrations for AI_Funnels, including payment processors, email providers, CRMs, analytics platforms, and webhooks.

### 1.1 Integration Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         INTEGRATION ARCHITECTURE                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  AI_Funnels Core Platform                                                    │
│       │                                                                      │
│       ▼                                                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    Integration Layer                                 │   │
│  │  ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐           │   │
│  │  │  Payment  │ │  Email    │ │   CRM     │ │ Analytics │           │   │
│  │  │  Gateway  │ │ Provider  │ │  Systems  │ │ Platforms │           │   │
│  │  └─────┬─────┘ └─────┬─────┘ └─────┬─────┘ └─────┬─────┘           │   │
│  └────────┼─────────────┼─────────────┼─────────────┼───────────────┘   │
│           │             │             │             │                       │
│     ┌─────┴─────┐ ┌─────┴─────┐ ┌─────┴─────┐ ┌─────┴─────┐             │
│     │  Stripe   │ │ SendGrid  │ │ HubSpot   │ │ Meta      │             │
│     │  PayPal   │ │ AWS SES   │ │ Salesforce│ │ Google    │             │
│     │  Square   │ │ Mailgun   │ │ Pipedrive │ │ TikTok    │             │
│     └───────────┘ └───────────┘ └───────────┘ └───────────┘             │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    Webhook Integration                               │   │
│  │  ┌──────────────────────────────────────────────────────────────┐  │   │
│  │  │  Incoming Webhooks (Payment confirmations, CRM updates)        │  │   │
│  │  │  Outgoing Webhooks (Event streaming, external automation)      │  │   │
│  │  └──────────────────────────────────────────────────────────────┘  │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Payment Processing

### 2.1 Stripe Integration

#### Overview
Primary payment processor with deep integration.

```typescript
// Configuration
interface StripeConfig {
  publishableKey: string;
  secretKey: string; // Encrypted, server-side only
  webhookSecret: string;
  
  // Additional settings
  settings: {
    automaticTax: boolean;
    captureMethod: 'automatic' | 'manual';
    allowPromotions: boolean;
    
    // Payment methods
    paymentMethods: ('card' | 'sepa_debit' | 'ideal' | 'link')[];
    
    // 3D Secure
    request3dSecure: 'automatic' | 'any' | 'challenge';
  };
}

// Integration endpoints
const STRIPE_WEBHOOK_EVENTS = [
  'payment_intent.succeeded',
  'payment_intent.payment_failed',
  'customer.subscription.created',
  'customer.subscription.updated',
  'customer.subscription.deleted',
  'invoice.payment_succeeded',
  'invoice.payment_failed',
  'charge.refunded',
  'checkout.session.completed',
];
```

#### Flow: One-Time Payment

```
┌─────────────┐        ┌─────────────┐        ┌─────────────┐
│   Client    │───────▶│    API      │───────▶│   Stripe    │
└─────────────┘        └─────────────┘        └─────────────┘
       │                      │                      │
       │ 1. Create Order      │                      │
       │─────────────────────▶│                      │
       │                      │ 2. Create PI         │
       │                      │─────────────────────▶│
       │                      │ 3. Return client_secret
       │ 4. client_secret     │◀─────────────────────│
       │◀─────────────────────│                      │
       │                      │                      │
       │ 5. Confirm Payment   │                      │
       │ (with Stripe.js)     │                      │
       │───────────────────────────────────────────────▶│
       │                      │                      │
       │                      │ 6. Webhook: succeeded │
       │                      │◀─────────────────────│
       │                      │                      │
       │ 7. Order confirmed   │                      │
       │◀─────────────────────│                      │
```

#### API Endpoints

```typescript
// Create payment intent
POST /api/v1/payments/stripe/intent
Request: {
  orderId: string;
  amount: number;
  currency: string;
  customerEmail: string;
  metadata: Record<string, string>;
}

Response: {
  clientSecret: string;
  ephemeralKey?: string; // For mobile SDK
  customerId?: string;
}

// Verify payment
POST /api/v1/payments/stripe/verify
Request: {
  paymentIntentId: string;
}

Response: {
  status: 'succeeded' | 'processing' | 'requires_action' | 'failed';
  orderId: string;
  receiptUrl?: string;
}
```

### 2.2 PayPal Integration

#### Overview
Secondary payment option for buyer flexibility.

```typescript
// Configuration
interface PayPalConfig {
  clientId: string;
  clientSecret: string;
  environment: 'sandbox' | 'production';
  
  settings: {
    intent: 'capture' | 'authorize';
    landingPage: 'login' | 'billing';
    shippingPreference: 'get_from_file' | 'no_shipping' | 'set_provided_address';
    userAction: 'continue' | 'pay_now';
  };
}

// PayPal SDK loading
function loadPayPalSDK(config: PayPalConfig): Promise<void> {
  return new Promise((resolve) => {
    const script = document.createElement('script');
    script.src = `https://www.paypal.com/sdk/js?client-id=${config.clientId}&currency=USD`;
    script.onload = resolve;
    document.body.appendChild(script);
  });
}
```

#### Flow: PayPal Checkout

```
┌─────────────┐        ┌─────────────┐        ┌─────────────┐
│   Client    │───────▶│    API      │───────▶│   PayPal    │
└─────────────┘        └─────────────┘        └─────────────┘
       │                      │                      │
       │ 1. Create Order      │                      │
       │─────────────────────▶│                      │
       │                      │ 2. Create PayPal Order│
       │                      │─────────────────────▶│
       │ 3. PayPalOrderId     │◀─────────────────────│
       │◀─────────────────────│                      │
       │                      │                      │
       │ 4. Client authorizes PayPal             │
       │───────────────────────────────────────────────▶│
       │                      │                      │
       │ 5. onApprove callback│                      │
       │───────────────────────────────────────────────▶│
       │                      │                      │
       │ 6. Capture payment   │                      │
       │─────────────────────▶│─────────────────────▶│
       │                      │                      │
       │ 7. Order complete    │                      │
       │◀─────────────────────│                      │
```

### 2.3 Payment Flow Comparison

| Feature | Stripe | PayPal | Square |
|---------|--------|--------|--------|
| **One-time payments** | ✅ | ✅ | ✅ |
| **Subscriptions** | ✅ | ✅ | ✅ |
| **Saved payment methods** | ✅ | ✅ | ✅ |
| **Apple Pay** | ✅ | ✅ | ❌ |
| **Google Pay** | ✅ | ✅ | ✅ |
| **BNPL (Klarna, Affirm)** | ✅ | ✅ | ✅ |
| **Crypto** | ❌ | ✅ | ❌ |
| **Fee** | 2.9% + $0.30 | 2.9% + $0.30 | 2.9% + $0.10 |
| **Setup Speed** | Fast | Fast | Fast |
| **International** | Excellent | Excellent | Good |

### 2.4 Order Bump & Upsell

```typescript
// Order Bump (at checkout)
interface OrderBumpOffer {
  id: string;
  product: Product;
  position: 'above' | 'below' | 'inline'; // Position in checkout
  preSelected: boolean; // Checked by default
  description: string;
  
  // Discount for bump
  priceOverride?: number;
  discountPercent?: number;
}

// Upsell (after main purchase)
interface UpsellOffer {
  id: string;
  product: Product;
  timer?: {
    duration: number; // seconds
    message: string;
  };
  oneClick: boolean; // No re-entry of payment info
  
  // Display options
  template: 'classic' | 'video' | 'comparison';
  videoUrl?: string;
  guaranteeText?: string;
}

// One-click upsell flow
async function processOneClickUpsell(
  orderId: string,
  upsell: UpsellOffer
): Promise<UpsellResult> {
  // Use saved payment method from main order
  const order = await getOrder(orderId);
  const paymentMethod = order.savedPaymentMethod;
  
  // Charge immediately without additional confirmation
  const charge = await stripe.paymentIntents.create({
    amount: upsell.product.price * 100,
    customer: order.customerId,
    payment_method: paymentMethod.id,
    off_session: true,
    confirm: true,
    metadata: { upsellId: upsell.id }
  });
  
  return { success: charge.status === 'succeeded', charge };
}
```

---

## 3. Email Providers

### 3.1 Native Email Platform

Built-in email for all workspaces with fallback to external providers.

```typescript
// Native email configuration
interface NativeEmailConfig {
  enabled: boolean;
  dailyLimit: number;
  
  // SMTP settings (for advanced users)
  smtp?: {
    host: string;
    port: number;
    username: string;
    password: string;
    encryption: 'tls' | 'ssl' | 'none';
  };
  
  // Sending domain
  sendingDomain?: string;
  
  // IP warm-up tracking
  ipReputation: 'warm' | 'cold' | 'established';
}
```

### 3.2 SendGrid Integration

```typescript
// SendGrid configuration
interface SendGridConfig {
  apiKey: string;
  
  // Settings
  settings: {
    ipPool?: string;
    bypassListManagement: boolean;
    sandboxMode: boolean;
  };
  
  // Tracking
  tracking: {
    clickTracking: boolean;
    openTracking: boolean;
    subscriptionTracking: boolean;
  };
}

// Send email via SendGrid
async function sendEmailViaSendGrid(
  email: Email,
  config: SendGridConfig
): Promise<SendResult> {
  const message = {
    to: [{ email: email.to }],
    from: { email: email.fromEmail, name: email.fromName },
    subject: email.subject,
    html: email.contentHtml,
    text: email.contentText,
    customArgs: {
      workspaceId: email.workspaceId,
      campaignId: email.campaignId,
      emailId: email.id
    },
    trackingSettings: {
      clickTracking: { enable: config.tracking.clickTracking },
      openTracking: { enable: config.tracking.openTracking }
    }
  };
  
  const response = await fetch('https://api.sendgrid.com/v3/mail/send', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${config.apiKey}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(message)
  });
  
  return { success: response.ok, messageId: response.headers.get('X-Message-Id') };
}

// SendGrid webhook events
const SENDGRID_WEBHOOK_EVENTS = [
  'processed',
  'dropped',
  'delivered',
  'deferred',
  'bounce',
  'open',
  'click',
  'spamreport',
  'unsubscribe',
  'group_unsubscribe',
  'group_resubscribe',
];
```

### 3.3 AWS SES Integration

```typescript
// SES configuration
interface SESConfig {
  region: string;
  accessKeyId: string;
  secretAccessKey: string;
  
  // Verified identities
  fromEmail: string;
  fromName: string;
  
  // Configuration set
  configurationSetName?: string;
  
  // Reputation
  reputation: {
    bouncingRate: number;
    complaintRate: number;
    status: 'pending' | 'active' | 'suspended';
  };
}

// SES webhook handling (via SNS)
interface SNSNotification {
  Type: 'Notification' | 'SubscriptionConfirmation';
  Message: string; // JSON string containing SES event
  TopicArn: string;
}
```

### 3.4 Email Provider Comparison

| Feature | Native | SendGrid | AWS SES | Mailgun |
|---------|--------|----------|---------|---------|
| **Free Tier** | Limited | 100/day | 62,000/mo (EC2) | 5,000/3mo |
| **Cost/1K** | N/A | $0.50 | $0.10 | $0.80 |
| **Deliverability** | Good | Excellent | Good | Good |
| **Template Editor** | ✅ | ❌ | ❌ | ❌ |
| **Analytics** | ✅ | ✅ | ✅ | ✅ |
| **Transactional** | ✅ | ✅ | ✅ | ✅ |
| **Marketing** | ✅ | ✅ | ❌ | ✅ |
| **Dedicated IP** | ❌ | ✅ | ✅ | ✅ |

### 3.5 Email Templates

```typescript
// Template system
interface EmailTemplate {
  id: string;
  name: string;
  
  // Content
  subject: string;
  preheader: string;
  html: string;
  text: string;
  
  // Design
  fontFamily: string;
  colors: {
    background: string;
    primary: string;
    text: string;
    link: string;
  };
  
  // Variables
  variables: TemplateVariable[];
}

interface TemplateVariable {
  name: string;
  type: 'text' | 'image' | 'url' | 'number';
  defaultValue?: string;
  required: boolean;
}

// Variable substitution
function substituteVariables(
  template: EmailTemplate,
  data: Record<string, string>
): { subject: string; html: string; text: string } {
  const subject = template.subject.replace(/\{\{(\w+)\}\}/g, (match, key) => {
    return data[key] || match;
  });
  
  const html = template.html.replace(/\{\{(\w+)\}\}/g, (match, key) => {
    return escapeHtml(data[key] || match);
  });
  
  const text = template.text.replace(/\{\{(\w+)\}\}/g, (match, key) => {
    return data[key] || match;
  });
  
  return { subject, html, text };
}
```

---

## 4. CRM Integrations

### 4.1 HubSpot Integration

```typescript
// HubSpot configuration
interface HubSpotConfig {
  portalId: string;
  accessToken: string; // OAuth token
  refreshToken: string;
  tokenExpiresAt: Date;
  
  // Mapping configuration
  fieldMapping: {
    contact: Record<AIField, HubSpotField>;
    deal: Record<AIOpportunity, HubSpotDeal>;
  };
  
  // Sync settings
  syncSettings: {
    syncContacts: boolean;
    syncDeals: boolean;
    syncActivities: boolean;
    syncFrequency: 'realtime' | 'hourly' | 'daily';
  };
}

// Contact sync to HubSpot
async function syncContactToHubSpot(
  contact: Contact,
  config: HubSpotConfig
): Promise<SyncResult> {
  const hubSpotContact = {
    properties: {
      email: contact.email,
      firstname: contact.firstName,
      lastname: contact.lastName,
      phone: contact.phone,
      company: contact.company,
      lifecyclestage: mapLeadStatus(contact.leadStatus),
      // Custom properties
      aifunnels_contact_id: contact.id,
      aifunnels_lead_score: contact.leadScore,
    }
  };
  
  const response = await fetch(
    'https://api.hubapi.com/crm/v3/objects/contacts',
    {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${config.accessToken}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(hubSpotContact)
    }
  );
  
  return { success: response.ok, hubSpotId: response.id };
}

// HubSpot webhook events
const HUBSPOT_WEBHOOK_EVENTS = [
  'contact.creation',
  'contact.deletion',
  'contact.propertyChange',
  'deal.creation',
  'deal.deletion',
  'deal.propertyChange',
];
```

### 4.2 Salesforce Integration

```typescript
// Salesforce configuration
interface SalesforceConfig {
  instanceUrl: string;
  accessToken: string;
  refreshToken: string;
  tokenExpiresAt: Date;
  
  // API version
  apiVersion: string; // e.g., "v59.0"
  
  // Field mappings
  mappings: {
    contact: SalesforceFieldMapping;
    opportunity: SalesforceOpportunityMapping;
    task: SalesforceTaskMapping;
  };
}

// Contact sync to Salesforce
async function syncContactToSalesforce(
  contact: Contact,
  config: SalesforceConfig
): Promise<SyncResult> {
  const salesforceContact = {
    Email: contact.email,
    FirstName: contact.firstName,
    LastName: contact.lastName,
    Phone: contact.phone,
    Title: contact.jobTitle,
    Company: contact.company,
    LeadSource: contact.leadSource,
    // Custom fields
    AIFunnels_Contact_ID__c: contact.id,
    AIFunnels_Lead_Score__c: contact.leadScore,
    AIFunnels_Status__c: contact.status,
  };
  
  const response = await fetch(
    `${config.instanceUrl}/services/data/${config.apiVersion}/sobjects/Contact`,
    {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${config.accessToken}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(sfContact)
    }
  );
  
  return { success: response.ok, salesforceId: response.id };
}

// Platform event subscription
interface SalesforcePlatformEvent {
  event: {
    replayId: number;
    type: string;
  };
  payload: {
    Contact__c?: string;
    Opportunity__c?: string;
    ChangeType__c: 'CREATE' | 'UPDATE' | 'DELETE';
    ChangedFields__c: string;
  };
}
```

### 4.3 Pipedrive Integration

```typescript
// Pipedrive configuration
interface PipedriveConfig {
  apiToken: string;
  companyDomain: string;
  
  // Pipeline mapping
  pipelineMapping: {
    aifunnelsStage: string;
    pipedriveStageId: number;
  }[];
}

// Deal sync to Pipedrive
async function syncDealToPipedrive(
  order: Order,
  config: PipedriveConfig
): Promise<SyncResult> {
  const deal = {
    title: `Order ${order.orderNumber}`,
    value: order.totalAmount,
    currency: order.currency,
    person_id: await getOrCreatePerson(order.contact, config),
    stage_id: config.pipelineMapping.find(
      m => m.aifunnelsStage === order.status
    )?.pipedriveStageId,
    custom_fields: {
      aifunnels_order_id: order.id,
      aifunnels_funnel: order.funnelId,
    }
  };
  
  const response = await fetch(
    `https://${config.companyDomain}.pipedrive.com/v1/deals`,
    {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ ...deal, api_token: config.apiToken })
    }
  );
  
  return { success: response.success, pipedriveId: response.data?.id };
}
```

### 4.4 CRM Comparison

| Feature | HubSpot | Salesforce | Pipedrive |
|---------|---------|------------|-----------|
| **Free Tier** | ✅ | ❌ | Trial only |
| **Price/User** | Free-$99+ | $25-$300+ | $12.50-$99 |
| **Ease of Setup** | Easy | Complex | Easy |
| **Custom Fields** | ✅ | ✅ | ✅ |
| **API Quality** | Excellent | Good | Good |
| **Real-time Sync** | ✅ | ✅ | ❌ |
| **Activity Logging** | ✅ | ✅ | ✅ |
| **Marketing Automation** | ✅ | ✅ | Limited |

---

## 5. Analytics Integrations

### 5.1 Meta Pixel (Facebook)

```typescript
// Meta Pixel configuration
interface MetaPixelConfig {
  pixelId: string;
  
  // Advanced matching
  advancedMatching: {
    em: boolean; // Email
    fn: boolean; // First name
    ln: boolean; // Last name
    ph: boolean; // Phone
    external_id: boolean;
  };
  
  // Event configuration
  events: {
    pageView: boolean;
    viewContent: boolean;
    lead: boolean;
    purchase: boolean;
    initiateCheckout: boolean;
    addToCart: boolean;
  };
}

// Meta Pixel events
const META_PIXEL_EVENTS = {
  PageView: { trigger: 'page_load' },
  ViewContent: { trigger: 'funnel_view' },
  Lead: { trigger: 'optin_submit' },
  InitiateCheckout: { trigger: 'checkout_start' },
  Purchase: { trigger: 'order_complete' },
  AddToCart: { trigger: 'order_bump_accept' },
  CompleteRegistration: { trigger: 'contact_created' },
  Contact: { trigger: 'contact_form_submit' },
};

// Server-side conversion API
async function sendMetaConversionAPI(
  event: PixelEvent,
  config: MetaPixelConfig
): Promise<void> {
  const payload = {
    data: [{
      event_name: event.name,
      event_time: Math.floor(Date.now() / 1000),
      event_source_url: event.url,
      action_source: 'website',
      user_data: {
        em: hashEmail(event.email),
        fn: hashString(event.firstName),
        ln: hashString(event.lastName),
        external_id: event.contactId,
        // fbp and fbc from cookies
        fbp: getFbpFromCookie(),
        fbc: getFbcFromCookie(),
      },
      custom_data: event.customData
    }]
  };
  
  await fetch(`https://graph.facebook.com/v18.0/${config.pixelId}/events`, {
    method: 'POST',
    body: JSON.stringify(payload)
  });
}
```

### 5.2 Google Analytics 4

```typescript
// GA4 configuration
interface GA4Config {
  measurementId: string; // G-XXXXXXXX
  apiSecret?: string; // For server-side tracking
  
  // Enhanced measurement
  enhancedMeasurement: {
    pageViews: boolean;
    scrolls: boolean;
    outboundClicks: boolean;
    siteSearch: boolean;
    videoEngagement: boolean;
    fileDownloads: boolean;
  };
  
  // Custom events
  customEvents: string[];
}

// GA4 event structure
interface GA4Event {
  name: string;
  params?: Record<string, string | number | boolean>;
}

// E-commerce events
const GA4_ECOMMERCE_EVENTS = {
  view_item_list: { trigger: 'funnel_list_view' },
  select_item: { trigger: 'funnel_select' },
  view_item: { trigger: 'page_view' },
  add_to_cart: { trigger: 'order_bump_add' },
  begin_checkout: { trigger: 'checkout_start' },
  purchase: { trigger: 'order_complete' },
  refund: { trigger: 'order_refund' },
};

// Server-side GA4 (for reliability)
async function sendGA4Event(
  event: GA4Event,
  config: GA4Config
): Promise<void> {
  const payload = {
    client_id: getOrCreateClientId(),
    events: [{
      name: event.name,
      params: {
        ...event.params,
        session_id: getSessionId(),
        engagement_time_msec: getEngagementTime(),
      }
    }]
  };
  
  await fetch(
    `https://www.google-analytics.com/mp/collect?measurement_id=${config.measurementId}&api_secret=${config.apiSecret}`,
    {
      method: 'POST',
      body: JSON.stringify(payload)
    }
  );
}
```

### 5.3 TikTok Pixel

```typescript
// TikTok Pixel configuration
interface TikTokPixelConfig {
  pixelId: string;
  
  // Event tracking
  events: {
    pageView: boolean;
    viewContent: boolean;
    addToCart: boolean;
    placeOrder: boolean;
    completePayment: boolean;
  };
}

// TikTok events
const TIKTOK_EVENTS = {
  ViewContent: { trigger: 'page_view' },
  ClickButton: { trigger: 'button_click' },
  CompleteRegistration: { trigger: 'optin_submit' },
  AddToCart: { trigger: 'order_bump_accept' },
  PlaceAnOrder: { trigger: 'checkout_start' },
  CompletePayment: { trigger: 'order_complete' },
};
```

### 5.4 Analytics Provider Comparison

| Feature | Meta Pixel | Google Analytics | TikTok |
|---------|-----------|-------------------|--------|
| **Cost** | Free | Free | Free |
| **Attribution** | 7-day click | Data-driven | 7-day click |
| **iOS 14+ Impact** | High | Medium | Medium |
| **Offline Conversions** | ✅ | ✅ | ❌ |
| **CAPI (Server-side)** | ✅ | ✅ | ✅ |
| **Audience Building** | Excellent | Good | Good |
| **Cross-device** | Good | Excellent | Limited |

---

## 6. Webhook System

### 6.1 Incoming Webhooks

```typescript
// Webhook endpoint handler
POST /webhooks/incoming/:provider

// Verification middleware
async function verifyWebhookSignature(
  req: Request,
  provider: string
): Promise<boolean> {
  const signature = req.headers['x-signature'] || req.headers['stripe-signature'];
  const payload = req.body;
  
  switch (provider) {
    case 'stripe':
      return stripe.webhooks.constructEvent(
        payload,
        signature,
        process.env.STRIPE_WEBHOOK_SECRET
      );
    case 'paypal':
      return verifyPayPalSignature(payload, signature);
    case 'sendgrid':
      return verifySendGridSignature(payload, signature);
    default:
      // Generic HMAC verification
      return verifyHMAC(payload, signature, config.webhookSecret);
  }
}

// Process webhook event
async function processIncomingWebhook(
  event: WebhookEvent
): Promise<void> {
  switch (event.provider) {
    case 'stripe':
      await processStripeEvent(event);
      break;
    case 'paypal':
      await processPayPalEvent(event);
      break;
    case 'sendgrid':
      await processEmailEvent(event);
      break;
    case 'hubspot':
      await processHubSpotEvent(event);
      break;
  }
}
```

### 6.2 Outgoing Webhooks

```typescript
// Outgoing webhook configuration
interface OutgoingWebhook {
  id: string;
  workspaceId: string;
  
  // Target
  name: string;
  url: string;
  method: 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE';
  headers: Record<string, string>;
  
  // Events to send
  events: string[]; // 'order.created', 'contact.updated'
  
  // Filtering
  filters: {
    conditions: FilterCondition[];
    operator: 'and' | 'or';
  };
  
  // Security
  secret: string; // For HMAC signature
  signatureHeader: string;
  
  // Retry policy
  retryPolicy: {
    maxRetries: number;
    backoffStrategy: 'fixed' | 'linear' | 'exponential';
    initialDelayMs: number;
  };
}

// Webhook delivery
async function deliverWebhook(
  webhook: OutgoingWebhook,
  event: PlatformEvent
): Promise<DeliveryResult> {
  const payload = JSON.stringify(event);
  const signature = generateHMACSignature(payload, webhook.secret);
  
  const response = await fetch(webhook.url, {
    method: webhook.method,
    headers: {
      'Content-Type': 'application/json',
      ...webhook.headers,
      [webhook.signatureHeader]: signature,
    },
    body: payload
  });
  
  return { success: response.ok, statusCode: response.status };
}
```

### 6.3 Event Payload Structure

```typescript
// Standard webhook payload
interface WebhookPayload {
  event: string; // 'order.created'
  eventId: string;
  timestamp: string; // ISO 8601
  webhookId: string;
  
  data: {
    // Resource data
    id: string;
    type: string;
    attributes: Record<string, unknown>;
    relationships?: Record<string, unknown>;
  };
  
  // Context
  workspace: {
    id: string;
    name: string;
  };
  
  // Links
  links: {
    self: string;
    related?: string;
  };
}

// Example: order.created
{
  "event": "order.created",
  "eventId": "evt_abc123",
  "timestamp": "2026-05-08T12:33:00Z",
  "webhookId": "wh_def456",
  "data": {
    "id": "ord_xyz789",
    "type": "order",
    "attributes": {
      "orderNumber": "AF-2024-0156",
      "total": 997.00,
      "currency": "USD",
      "status": "paid",
      "contact": {
        "email": "customer@example.com",
        "firstName": "John",
        "lastName": "Doe"
      }
    }
  },
  "workspace": {
    "id": "ws_ghi012",
    "name": "My Business"
  },
  "links": {
    "self": "https://api.aifunnels.io/v1/orders/ord_xyz789"
  }
}
```

---

## 7. Integration Status & Priority

| Integration | Status | Priority | Notes |
|-------------|--------|----------|-------|
| **Stripe** | Required | P0 | Primary payment |
| **PayPal** | Required | P0 | Secondary payment |
| **SendGrid** | Required | P0 | Email delivery |
| **AWS SES** | Required | P0 | Backup email |
| **HubSpot** | Required | P1 | Primary CRM |
| **Meta Pixel** | Required | P0 | Facebook ads |
| **Google Analytics** | Required | P0 | Web analytics |
| **TikTok Pixel** | Required | P1 | TikTok ads |
| **Salesforce** | Optional | P2 | Enterprise CRM |
| **Pipedrive** | Optional | P2 | Small business CRM |
| **Zapier** | Optional | P2 | General automation |
| **Segment** | Optional | P2 | CDP |
| **Mixpanel** | Optional | P3 | Product analytics |
| **Amplitude** | Optional | P3 | Product analytics |

---

## Appendix: Integration Setup Guides

### Stripe Setup
1. Create Stripe account
2. Enable payment methods
3. Configure webhook endpoint
4. Set up Connect (for platform payouts)

### Meta Pixel Setup
1. Create Business Manager account
2. Create Pixel
3. Configure Conversion API
4. Test events

### HubSpot Setup
1. Create OAuth app
2. Configure scopes
3. Set up webhook
4. Map custom fields

---

**Document Approval:**

| Role | Name | Date | Status |
|------|------|------|--------|
| Integration Lead | TBD | | Pending |
| Product Manager | TBD | | Pending |
