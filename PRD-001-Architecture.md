# PRD-001: AI_Funnels System Architecture

**Document Version:** 1.0  
**Last Updated:** 2026-05-08  
**Status:** Draft  
**Author:** Product Team  

---

## 1. Executive Summary

This document defines the complete system architecture for AI_Funnels, an AI-first funnel building platform designed to disrupt the traditional template-driven approach of competitors like ClickFunnels. The architecture prioritizes AI capabilities, real-time personalization, and scalable performance.

### Key Architectural Principles

1. **AI-Native-First:** Every component designed with AI integration in mind
2. **Edge-First Delivery:** Personalization happens at the edge for sub-100ms response times
3. **Real-Time Capabilities:** WebSocket connections for live AI generation progress
4. **Horizontal Scalability:** Stateless services with proper queue-based processing
5. **Multi-Tenant Security:** Workspace-based isolation with row-level security

---

## 2. High-Level System Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CLIENT LAYER                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
│  │   Web App    │  │   Mobile     │  │  Public      │  │  Admin       │   │
│  │  (Next.js)   │  │   (PWA)      │  │  Funnel      │  │  Dashboard   │   │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘   │
│                                                                              │
│  Tech Stack: Next.js 15, React 19, TypeScript, Tailwind CSS, Zustand        │
└─────────────────────────────────────────────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                            EDGE / CDN LAYER                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    CloudFlare Edge Network                           │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌────────────┐ │   │
│  │  │ Edge Cache  │  │ Rate Limit  │  │ Geo Routing │  │  Bot Mngmt │ │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └────────────┘ │   │
│  │                                                                              │
│  │  ┌─────────────────────────────────────────────────────────────────┐ │   │
│  │  │              Edge Functions ( personalization )                  │ │   │
│  │  │  • A/B test bucket assignment                                   │ │   │
│  │  │  • Geo-based personalization                                    │ │   │
│  │  │  • Device optimization                                          │ │   │
│  │  │  • Feature flags                                                │ │   │
│  │  └─────────────────────────────────────────────────────────────────┘ │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           API GATEWAY LAYER                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                        Vercel Edge Functions                         │   │
│  │                                                                              │
│  │  Middleware Stack:                                                     │   │
│  │  ├── JWT Authentication                                              │   │
│  │  ├── Rate Limiting (Redis-based)                                     │   │
│  │  ├── Request Validation (Zod)                                        │   │
│  │  ├── CORS Handling                                                   │   │
│  │  ├── API Versioning (v1, v2)                                          │   │
│  │  └── Request Logging                                                 │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                          APPLICATION LAYER                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    Backend API (Node.js + Fastify)                   │   │
│  │                        Deployed on Railway                            │   │
│  │                                                                              │
│  │  Core Services:                                                        │   │
│  │  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌─────────────┐ │   │
│  │  │ Auth Service │ │ Funnel Svc   │ │ Page Builder │ │  AI Service │ │   │
│  │  │ (JWT/Redis)  │ │ (CRUD/Ops)   │ │   (DND API)  │ │ (LangChain) │ │   │
│  │  └──────────────┘ └──────────────┘ └──────────────┘ └─────────────┘ │   │
│  │                                                                              │
│  │  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌─────────────┐ │   │
│  │  │ Analytics Svc│ │ Payment Svc  │ │ Webhook Svc  │ │   CRM Svc   │ │   │
│  │  │ (Clickhouse) │ │ (Stripe/PP)  │ │ (Queue/Mgr)  │ │ (HubSpot/SF)│ │   │
│  │  └──────────────┘ └──────────────┘ └──────────────┘ └─────────────┘ │   │
│  │                                                                              │
│  │  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌─────────────┐ │   │
│  │  │ Email Svc    │ │ Segment Svc  │ │ Experiment Svc│ │ Upload Svc │ │   │
│  │  │ (BullQueue)  │ │ (Auto-seg)   │ │ (A/B Optim)  │ │ (S3/Cloud) │ │   │
│  │  └──────────────┘ └──────────────┘ └──────────────┘ └─────────────┘ │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           DATA LAYER                                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Primary Database: MariaDB 11.x (Railway)                              │   │
│  │  ├── Connection Pooling (Prisma ORM)                                   │   │
│  │  ├── Read Replicas for analytics queries                              │   │
│  │  └── Automated backups (daily)                                         │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Cache Layer: Redis (Upstash Redis)                                    │   │
│  │  ├── Session Store                                                     │   │
│  │  ├── Rate Limiting counters                                            │   │
│  │  ├── Real-time feature flags                                           │   │
│  │  └── AI result caching (semantic cache)                              │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Queue System: BullMQ + Redis                                          │   │
│  │  ├── AI Generation Queue                                               │   │
│  │  ├── Email Sending Queue                                                 │   │
│  │  ├── Webhook Processing Queue                                          │   │
│  │  ├── Analytics Ingestion Queue                                         │   │
│  │  └── Scheduled Job Queue                                                 │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Vector Database: Pinecone (for AI embeddings)                         │   │
│  │  ├── Funnel template embeddings                                        │   │
│  │  ├── User behavior pattern vectors                                     │   │
│  │  └── Content similarity search                                         │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Analytics Store: ClickHouse Cloud                                     │   │
│  │  ├── Event streaming (high ingestion)                                  │   │
│  │  ├── Time-series analytics queries                                     │   │
│  │  └── ML feature store (aggregated)                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Object Storage: AWS S3 + CloudFront CDN                               │   │
│  │  ├── User uploaded images/files                                        │   │
│  │  ├── Generated AI assets                                               │   │
│  │  └── Backup archives                                                   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                        EXTERNAL SERVICE LAYER                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐         │
│  │   AI Providers   │  │  Payment Gateway │  │   Email/SMS      │         │
│  ├──────────────────┤  ├──────────────────┤  ├──────────────────┤         │
│  │ • OpenAI GPT-4o  │  │ • Stripe         │  │ • SendGrid       │         │
│  │ • Anthropic      │  │ • PayPal         │  │ • AWS SES        │         │
│  │   Claude 3.5     │  │ • Paddle         │  │ • Twilio         │         │
│  │ • LangChain      │  │ • Apple Pay      │  │ • Postmark       │         │
│  │ • Stability AI   │  │ • Google Pay     │  │ • Mailgun        │         │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘         │
│                                                                              │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐         │
│  │     CRM Tools    │  │   Analytics      │  │    Social        │         │
│  ├──────────────────┤  ├──────────────────┤  ├──────────────────┤         │
│  │ • HubSpot        │  │ • Segment        │  │ • Meta Pixel     │         │
│  │ • Salesforce     │  │ • Mixpanel       │  │ • Google Ads     │         │
│  │ • Pipedrive      │  │ • Amplitude      │  │ • TikTok Pixel   │         │
│  │ • Zoho CRM       │  │ • PostHog        │  │ • LinkedIn       │         │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘         │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Detailed Component Specifications

### 3.1 Frontend Architecture

#### Next.js Application Structure

```
/app                          # Next.js 15 App Router
├── (dashboard)              # Authenticated routes group
│   ├── workspaces/
│   │   ├── [id]/
│   │   │   ├── funnels/
│   │   │   ├── contacts/
│   │   │   ├── campaigns/
│   │   │   ├── analytics/
│   │   │   └── settings/
│   │   └── page.tsx
│   ├── builder/             # Visual funnel builder
│   │   ├── [funnelId]/
│   │   │   ├── page/[pageId]/
│   │   │   └── layout.tsx
│   └── layout.tsx           # Dashboard shell
├── (marketing)              # Public marketing site
├── (funnel)                 # Public funnel rendering
│   └── p/[funnelSlug]/
├── api/                     # API routes (webhooks, etc.)
├── actions/                 # Server Actions
└── layout.tsx

/components
├── ui/                      # Shadcn/ui components
├── builder/                 # Builder-specific components
│   ├── canvas/
│   ├── sidebar/
│   ├── toolbar/
│   ├── properties/
│   └── elements/
├── ai/                      # AI interface components
├── analytics/               # Analytics dashboard components
└── shared/

/lib
├── api/                     # API client functions
├── hooks/                   # Custom React hooks
├── stores/                  # Zustand stores
├── utils/                   # Utility functions
├── ai/                      # AI integration helpers
├── builder/                 # Builder logic
└── validations/             # Zod schemas

/types                       # Global TypeScript types
/public                      # Static assets
/styles                      # Global styles
```

#### State Management Architecture

```typescript
// Stores structure
stores/
├── auth-store.ts           # Auth state
├── workspace-store.ts      # Current workspace
├── builder-store.ts        # Builder state (complex)
├── ai-generation-store.ts  # AI generation UI state
└── analytics-store.ts      # Analytics dashboard state

// Builder Store (normalized state)
interface BuilderState {
  funnel: Funnel | null;
  currentPage: Page | null;
  elements: Record<string, Element>;  // Normalized
  selectedIds: string[];
  history: HistoryState[];
  clipboard: Element[];
  view: 'desktop' | 'tablet' | 'mobile';
  mode: 'edit' | 'preview' | 'code';
  ai: {
    isGenerating: boolean;
    progress: number;
    currentStep: string;
    suggestions: AISuggestion[];
  };
}
```

### 3.2 Backend API Architecture

#### Fastify Application Structure

```
/src
├── server.ts               # Application entry point
├── config/                 # Configuration management
├── plugins/                # Fastify plugins
│   ├── auth.ts            # JWT auth plugin
│   ├── rate-limit.ts      # Rate limiting
│   ├── cors.ts            # CORS setup
│   └── swagger.ts         # API documentation
├── routes/                 # Route definitions
│   ├── auth.routes.ts
│   ├── funnels.routes.ts
│   ├── pages.routes.ts
│   ├── elements.routes.ts
│   ├── ai.routes.ts
│   ├── payments.routes.ts
│   ├── webhooks.routes.ts
│   └── analytics.routes.ts
├── services/               # Business logic
│   ├── auth.service.ts
│   ├── funnel.service.ts
│   ├── ai.service.ts
│   ├── payment.service.ts
│   ├── webhook.service.ts
│   └── analytics.service.ts
├── controllers/            # Request handlers
├── models/                 # Database models (Prisma)
├── schemas/                # Zod validation schemas
├── middleware/             # Custom middleware
├── integrations/           # External API clients
│   ├── openai.client.ts
│   ├── anthropic.client.ts
│   ├── stripe.client.ts
│   ├── sendgrid.client.ts
│   └── hubspot.client.ts
├── queues/                 # BullMQ queue definitions
├── workers/                # Queue workers
├── utils/                  # Utilities
└── types/                  # TypeScript types
```

#### API Design Principles

```yaml
# REST API Standards

Naming:
  Resources: Plural nouns (funnels, not funnel)
  Actions: HTTP methods + paths
  Examples:
    GET    /api/v1/funnels           # List all
    POST   /api/v1/funnels           # Create
    GET    /api/v1/funnels/:id       # Get one
    PATCH  /api/v1/funnels/:id       # Update
    DELETE /api/v1/funnels/:id       # Delete
    POST   /api/v1/funnels/:id/clone # Custom action

Response Format:
  Success (2xx):
    data:       any           # Response payload
    meta:       object        # Pagination, counts
    
  Error (4xx, 5xx):
    error:
      code:     string        # Machine-readable code
      message:  string        # Human-readable message
      details:  object        # Validation errors, etc.

Authentication:
  JWT Bearer token in Authorization header
  Token contains: userId, workspaceIds[], role
  Refresh token rotation for security

Rate Limiting:
  Authenticated: 1000 req/min
  Unauthenticated: 60 req/min
  AI Generation: 30 req/min (separate limit)
```

### 3.3 Database Architecture

#### MariaDB Configuration

```yaml
# Database Infrastructure

Instance: MariaDB 11.x on Railway
Primary: Single write instance
Read Replicas: 2 replicas for analytics

Connection Pooling:
  Provider: Prisma ORM
  Pool Size: 20 connections per instance
  Timeout: 10s query timeout

Performance:
  - Query caching enabled
  - Proper indexes on all FKs
  - Partitioning on analytics tables
  
Backup:
  - Daily automated backups
  - Point-in-time recovery: 7 days
  - Cross-region replication available
```

#### Multi-Tenancy Strategy

```typescript
// Row-level security via workspace_id
// Every table has workspace_id column
// All queries filtered by user's workspaces

// Example Prisma Middleware
prisma.$use(async (params, next) => {
  if (params.model && shouldFilterByWorkspace(params.model)) {
    params.args.where = {
      ...params.args.where,
      workspaceId: { in: context.workspaceIds }
    };
  }
  return next(params);
});
```

### 3.4 AI Integration Architecture

#### AI Service Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      AI ORCHESTRATION                        │
│                     (LangChain + Fastify)                    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │  Prompt     │  │   Model     │  │   Output    │         │
│  │  Registry   │  │  Router     │  │  Parser     │         │
│  │             │  │             │  │             │         │
│  │ • Funnel    │  │ • GPT-4o    │  │ • JSON      │         │
│  │   prompts   │  │ • Claude    │  │   schema    │         │
│  │ • Copy      │  │ • Fallback  │  │ • Validator │         │
│  │   prompts   │  │   logic     │  │ • Retry     │         │
│  │ • Code      │  │             │  │   logic     │         │
│  │   prompts   │  │             │  │             │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    AI GENERATION QUEUE                       │
│                      (BullMQ + Redis)                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Job Types:                                                  │
│  ├── FUNNEL_GENERATION      (Priority: HIGH)              │
│  ├── COPY_GENERATION        (Priority: HIGH)               │
│  ├── IMAGE_GENERATION       (Priority: MEDIUM)             │
│  ├── LAYOUT_OPTIMIZATION    (Priority: MEDIUM)             │
│  └── ANALYTICS_PREDICTION   (Priority: LOW)                │
│                                                              │
│  Concurrency:                                                │
│  - 5 concurrent AI calls per generation type                │
│  - Rate limit: 50 API calls/min to OpenAI                   │
│  - Retry with exponential backoff                           │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                       AI PROVIDERS                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Primary: OpenAI GPT-4o                                    │
│    - Funnel generation                                      │
│    - Copywriting                                            │
│    - Code generation                                        │
│                                                              │
│  Secondary: Anthropic Claude 3.5 Sonnet                   │
│    - Complex reasoning                                      │
│    - Long-context tasks                                     │
│    - Fallback for OpenAI                                    │
│                                                              │
│  Image: DALL-E 3, Stability AI                            │
│    - Hero images                                            │
│    - Product thumbnails                                     │
│                                                              │
│  Embeddings: OpenAI text-embedding-3-large                │
│    - Vector search                                           │
│    - Similarity matching                                     │
└─────────────────────────────────────────────────────────────┘
```

#### AI Generation Flow

```typescript
// AI Generation Job Flow

interface AIGenerationJob {
  id: string;
  type: 'funnel' | 'copy' | 'image' | 'layout';
  userId: string;
  workspaceId: string;
  prompt: string;
  context?: {
    industry?: string;
    targetAudience?: string;
    tone?: string;
    existingFunnelId?: string;
  };
  outputSchema: ZodSchema;
}

// Processing Steps:
// 1. Pre-process: Enrich prompt with context
// 2. Prompt Template: Select appropriate template
// 3. Model Call: Stream response via OpenAI
// 4. Parse & Validate: Ensure output matches schema
// 5. Post-process: Transform to application format
// 6. Update Database: Save generated content
// 7. WebSocket Notify: Push result to client
```

### 3.5 Real-Time Communication Architecture

#### WebSocket Implementation

```typescript
// WebSocket Server (Socket.io)

// Connection Authentication
socket.on('connect', async () => {
  const token = socket.handshake.auth.token;
  const user = await verifyJWT(token);
  socket.join(`workspace:${user.workspaceId}`);
});

// AI Generation Progress Events
namespace AIGenerationEvents {
  export const STARTED = 'ai:generation:started';
  export const PROGRESS = 'ai:generation:progress';
  export const COMPLETED = 'ai:generation:completed';
  export const ERROR = 'ai:generation:error';
}

// Example Progress Event
{
  type: 'ai:generation:progress',
  data: {
    jobId: 'job_123',
    step: 'generating_copy',
    progress: 45,
    message: 'Creating compelling headlines...',
    partialResult?: any  // For streaming
  }
}
```

### 3.6 Caching Strategy

```typescript
// Multi-Layer Caching Strategy

// L1: React Query (Client-side)
const { data } = useQuery({
  queryKey: ['funnel', funnelId],
  queryFn: () => api.funnels.get(funnelId),
  staleTime: 1000 * 60 * 5, // 5 minutes
});

// L2: Redis (Edge/Server-side)
// Cache API responses by user + resource
await redis.setex(
  `cache:user:${userId}:funnel:${funnelId}`,
  300, // 5 minutes
  JSON.stringify(funnel)
);

// L3: Database Query Cache
// MariaDB query cache for repeated queries

// L4: CDN Cache (CloudFlare)
// Public funnel pages cached at edge
```

---

## 4. Security Architecture

### 4.1 Authentication System

```
┌─────────────────────────────────────────────────────────────┐
│                    AUTHENTICATION FLOW                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌────────┐ │
│  │  User    │───▶│  Next.js │───▶│ Fastify  │───▶│MariaDB │ │
│  │          │    │   Auth   │    │   API    │    │        │ │
│  └──────────┘    └──────────┘    └──────────┘    └────────┘ │
│       │                │               │              │     │
│       │                │               │              │     │
│       ▼                ▼               ▼              ▼     │
│  ┌────────────────────────────────────────────────────────┐│
│  │                    Auth Methods                          ││
│  ├────────────────────────────────────────────────────────┤│
│  │ • Email/Password (bcrypt)                              ││
│  │ • Google OAuth 2.0                                     ││
│  │ • GitHub OAuth                                         ││
│  │ • Magic Link (passwordless)                            ││
│  └────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘

JWT Token Structure:
{
  sub: "user_uuid",
  workspace_ids: ["ws_1", "ws_2"],
  role: "owner|admin|editor|viewer",
  iat: 1234567890,
  exp: 1234571490
}

Token Storage:
- Access Token: HttpOnly cookie (15 min expiry)
- Refresh Token: HttpOnly cookie (7 days expiry)
- CSRF Protection: Double-submit cookie pattern
```

### 4.2 Authorization Model

```typescript
// Role-Based Access Control (RBAC)

enum WorkspaceRole {
  OWNER = 'owner',      // Full access, can delete workspace
  ADMIN = 'admin',      // Manage users, billing, settings
  EDITOR = 'editor',    // Create/edit funnels
  VIEWER = 'viewer',    // View only, no edit
}

// Permission Matrix
const permissions = {
  'funnel:create': ['owner', 'admin', 'editor'],
  'funnel:delete': ['owner', 'admin'],
  'billing:manage': ['owner'],
  'user:invite': ['owner', 'admin'],
  'ai:generate': ['owner', 'admin', 'editor'],
};

// Middleware Implementation
async function requirePermission(
  permission: string,
  request: FastifyRequest
) {
  const user = request.user;
  const workspaceId = request.params.workspaceId;
  const role = await getUserRole(user.id, workspaceId);
  
  if (!permissions[permission].includes(role)) {
    throw new ForbiddenError('Insufficient permissions');
  }
}
```

### 4.3 Data Security

```
┌─────────────────────────────────────────────────────────────┐
│                     DATA SECURITY MEASURES                   │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Encryption at Rest:                                        │
│  ├── Database: AES-256 (MariaDB transparent encryption)    │
│  ├── Backups: Encrypted with customer-managed keys           │
│  └── File Storage: Server-side encryption (S3 SSE-S3)       │
│                                                              │
│  Encryption in Transit:                                     │
│  ├── TLS 1.3 for all connections                             │
│  ├── HSTS headers enforced                                   │
│  └── Certificate pinning (mobile)                            │
│                                                              │
│  Data Masking:                                              │
│  ├── API responses: Sensitive fields masked for non-owners ││
│  ├── Logs: PII redacted                                      │
│  └── Analytics: User IDs hashed                              │
│                                                              │
│  Data Retention:                                            │
│  ├── Soft delete: 30 days recovery window                    │
│  ├── Hard delete: Permanently removed                       │
│  └── Exports: User can export their data anytime           │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. Scalability & Performance

### 5.1 Horizontal Scaling Strategy

```
┌─────────────────────────────────────────────────────────────┐
│                    SCALING ARCHITECTURE                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Statelessness:                                             │
│  ├── API servers: Stateless, can scale horizontally         │
│  ├── Session: Stored in Redis (shared)                       │
│  └── File uploads: Direct to S3 (not through app server)    │
│                                                              │
│  Auto-Scaling Rules:                                        │
│  ├── Scale out: CPU > 70% or Response time > 500ms          │
│  ├── Scale in: CPU < 30% for 10 minutes                      │
│  └── Min: 2 instances, Max: 20 instances                    │
│                                                              │
│  Queue Workers:                                             │
│  ├── Separate worker processes for queue processing         │
│  ├── Scale independently based on queue depth               │
│  └── Priority queues ensure critical jobs first             │
└─────────────────────────────────────────────────────────────┘
```

### 5.2 Performance Targets

| Metric | Target | Measurement |
|--------|--------|-------------|
| Page Load (Builder) | < 2s | Lighthouse TTI |
| Page Load (Public Funnel) | < 1s | Lighthouse TTI |
| API Response (p95) | < 200ms | Application metrics |
| AI Generation | < 30s | End-to-end |
| Time to Interactive | < 3.5s | Lighthouse TTI |
| First Contentful Paint | < 1s | Lighthouse FCP |

### 5.3 Database Optimization

```sql
-- Performance Indexes
CREATE INDEX idx_funnels_workspace_id ON funnels(workspace_id);
CREATE INDEX idx_funnels_status ON funnels(status);
CREATE INDEX idx_pages_funnel_id ON pages(funnel_id);
CREATE INDEX idx_elements_page_id ON elements(page_id);
CREATE INDEX idx_contacts_workspace_email ON contacts(workspace_id, email);
CREATE INDEX idx_analytics_events_timestamp ON analytics_events(event_time);
CREATE INDEX idx_orders_contact_id ON orders(contact_id);

-- Composite indexes for common queries
CREATE INDEX idx_funnels_workspace_status ON funnels(workspace_id, status, updated_at);
```

---

## 6. Monitoring & Observability

### 6.1 Logging Strategy

```typescript
// Structured Logging (Pino)
{
  level: 'info',
  message: 'Funnel created successfully',
  timestamp: '2026-05-08T12:33:00Z',
  service: 'funnel-service',
  traceId: 'abc-123-def',
  userId: 'user_123',
  workspaceId: 'ws_456',
  metadata: {
    funnelId: 'funnel_789',
    template: 'ai-generated',
    generationTime: 12.5
  }
}
```

### 6.2 Monitoring Stack

```
┌─────────────────────────────────────────────────────────────┐
│                    OBSERVABILITY STACK                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Application Performance:                                   │
│  ├── Datadog / New Relic (APM)                             │
│  ├── Distributed tracing (OpenTelemetry)                   │
│  └── Error tracking (Sentry)                               │
│                                                              │
│  Infrastructure:                                              │
│  ├── Railway metrics dashboard                             │
│  ├── CloudFlare analytics                                   │
│  └── Redis metrics (Upstash)                               │
│                                                              │
│  Business Metrics:                                          │
│  ├── PostHog (product analytics)                           │
│  ├── Custom ClickHouse dashboards                          │
│  └── AI model performance tracking                         │
│                                                              │
│  Alerting:                                                  │
│  ├── PagerDuty for critical issues                         │
│  ├── Slack alerts for warnings                             │
│  └── Email digests for trends                              │
└─────────────────────────────────────────────────────────────┘
```

### 6.3 Key Metrics Dashboard

| Category | Metric | Alert Threshold |
|----------|--------|----------------|
| Availability | Uptime | < 99.9% |
| Performance | API p95 latency | > 500ms |
| Performance | AI gen duration | > 60s |
| Errors | 5xx rate | > 0.1% |
| Business | Failed payments | > 2% |
| Infrastructure | DB connections | > 80% |
| Infrastructure | Redis memory | > 80% |

---

## 7. Deployment & DevOps

### 7.1 CI/CD Pipeline

```yaml
# GitHub Actions Workflow

name: Deploy AI_Funnels

on:
  push:
    branches: [main, staging]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm ci
      - run: npm run lint
      - run: npm run test
      - run: npm run test:e2e

  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      # Frontend (Vercel)
      - name: Deploy to Vercel
        run: vercel --prod
        if: github.ref == 'refs/heads/main'
      
      # Backend (Railway)
      - name: Deploy to Railway
        run: railway up
        if: github.ref == 'refs/heads/main'
      
      # Database Migrations
      - name: Run Migrations
        run: npx prisma migrate deploy
```

### 7.2 Environment Configuration

```
┌─────────────────────────────────────────────────────────────┐
│                    ENVIRONMENT SETUP                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Development:                                               │
│  ├── Local Next.js (localhost:3000)                         │
│  ├── Local Fastify (localhost:3001)                         │
│  └── Local MariaDB (Docker)                                │
│                                                              │
│  Staging:                                                   │
│  ├── Vercel Preview Deployments                            │
│  ├── Railway Staging Environment                           │
│  └── Railway staging database                              │
│                                                              │
│  Production:                                                │
│  ├── Vercel Production                                     │
│  ├── Railway Production                                    │
│  └── Railway production database (with read replicas)     │
└─────────────────────────────────────────────────────────────┘
```

### 7.3 Infrastructure as Code

```typescript
// Railway + Terraform (future state)

// Database
resource "railway_database" "main" {
  name     = "ai-funnels-db"
  engine   = "mariadb"
  version  = "11.2"
  instance_size = "medium"
}

// Redis
resource "railway_redis" "cache" {
  name = "ai-funnels-redis"
}

// Service
resource "railway_service" "api" {
  name       = "ai-funnels-api"
  source     = "github.com/WembassyCo/ai_funnels"
  branch     = "main"
  root_directory = "/apps/api"
  
  env_vars = {
    DATABASE_URL = railway_database.main.connection_string
    REDIS_URL    = railway_redis.cache.connection_string
  }
}
```

---

## 8. Disaster Recovery

### 8.1 Backup Strategy

```
┌─────────────────────────────────────────────────────────────┐
│                     BACKUP STRATEGY                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Database:                                                  │
│  ├── Automated daily backups (retention: 30 days)           │
│  ├── Point-in-time recovery (7 days)                         │
│  ├── Cross-region replication (enterprise tier)             │
│  └── Quarterly restoration tests                           │
│                                                              │
│  File Storage:                                              │
│  ├── S3 versioning enabled                                  │
│  ├── Cross-region replication to us-west-2                 │
│  └── Lifecycle policies for old versions                   │
│                                                              │
│  Configuration:                                             │
│  ├── Infrastructure as Code in git                          │
│  └── Environment secrets in Railway (encrypted)            │
└─────────────────────────────────────────────────────────────┘
```

### 8.2 Recovery Objectives

| Component | RPO | RTO |
|-----------|-----|-----|
| Database | 1 hour | 2 hours |
| File Storage | 0 (real-time) | 1 hour |
| Application | N/A (stateless) | 10 minutes |

---

## 9. Appendix

### 9.1 Technology Selection Rationale

| Component | Selected | Alternatives Considered | Reason |
|-----------|----------|------------------------|--------|
| Frontend Framework | Next.js 15 | Remix, Astro, Vue | SSR, App Router, ecosystem |
| Backend Framework | Fastify | Express, NestJS | Performance, async/await |
| Database | MariaDB | PostgreSQL, MySQL | Railway native support |
| ORM | Prisma | Drizzle, TypeORM | Type safety, migrations |
| Cache | Redis | Memcached | Sessions, queues, features |
| Queue | BullMQ | RabbitMQ, SQS | Redis-based, monitoring |
| AI | LangChain | Direct API calls | Orchestration, fallbacks |
| Hosting Frontend | Vercel | Netlify, AWS | Next.js optimization |
| Hosting Backend | Railway | Render, Fly.io | Developer experience |

### 9.2 Reference Documents

- [PRD-002: Database Schema](./PRD-002-Database-Schema.md)
- [PRD-003: Backend API](./PRD-003-Backend-API.md)
- [PRD-004: Frontend Components](./PRD-004-Frontend-Components.md)

---

**Document Approval:**

| Role | Name | Date | Status |
|------|------|------|--------|
| Tech Lead | TBD | | Pending |
| Product Manager | TBD | | Pending |
| Security Lead | TBD | | Pending |
