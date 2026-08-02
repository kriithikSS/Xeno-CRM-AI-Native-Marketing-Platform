# XENO CRM — Complete Project Documentation
### Every file, every function, every flow — in full detail

| | |
|---|---|
| **Author** | Kriithik SS |
| **Project** | Xeno CRM — AI-Native Marketing Platform |
| **Stack** | Node.js · Hono · Prisma · PostgreSQL · React · Vite · Google Gemini AI |

---

## 1. WHAT IS XENO CRM?

**Xeno CRM** is a full-stack, AI-powered Customer Relationship Management (CRM) platform built specifically for **Indian e-commerce brands**. It covers the complete marketing lifecycle:

1. **Customer Data Platform** — stores, enriches, and segments customers using RFM scoring
2. **Campaign Engine** — creates, schedules, and sends multi-channel marketing campaigns (Email, SMS, WhatsApp, Push)
3. **AI Layer** — uses Google Gemini AI to automatically build segments, write personalized messages, run agentic campaigns, and generate post-campaign insights
4. **RAG Marketing Intelligence** — a chatbot that learns from past campaign data via vector similarity search
5. **Real-time Analytics** — tracks delivery, opens, clicks, and conversions with a live dashboard
6. **Abandoned Cart Recovery** — detects and alerts on abandoned shopping carts

The platform is targeted at marketing teams in Indian retail/e-commerce who want AI-assisted marketing automation without needing data science expertise.

---

## 2. HIGH-LEVEL ARCHITECTURE

```
┌──────────────────────────────────────────────────────────────┐
│               React + Vite SPA (Frontend)                    │
│  Port 5173 │ TailwindCSS │ Zustand │ React Query │ Recharts  │
└─────────────────────────┬────────────────────────────────────┘
                          │ HTTP REST + SSE Streaming
                          │ Proxied via Vite dev server
┌─────────────────────────▼────────────────────────────────────┐
│              Hono API Server (Backend Node.js)               │
│  Port 3000 │ 10 route groups │ JWT Auth │ Zod Validation     │
└───┬───────────────┬──────────────────┬────────────────────────┘
    │               │                  │
┌───▼───┐     ┌─────▼──────┐    ┌──────▼─────────────────────┐
│ Postgres│   │   Redis    │    │  Google Gemini AI API      │
│ Prisma │   │  (BullMQ)  │    │  + Xenova local embeddings │
│pgvector│   │  Queues &  │    │  + pgvector RAG search     │
└───────┘    │  Workers   │    └────────────────────────────┘
             └────────────┘
                  │
    ┌─────────────┴──────────────────────┐
    │        BullMQ Background Workers  │
    │  campaignDispatch │ channelSend   │
    │  healthCompute    │ insightsGen   │
    └───────────────────────────────────┘
         │                  │
    ┌────▼────┐        ┌─────▼──────┐
    │Nodemailer│       │  Twilio    │
    │  SMTP   │        │ WhatsApp   │
    └─────────┘        └────────────┘
```

---

## 3. REPOSITORY STRUCTURE

```
CRM/
├── xeno-crm-backend/
│   ├── prisma/
│   │   ├── schema.prisma          ← Full PostgreSQL schema (384 lines)
│   │   ├── seed.ts                ← Seeds 1000 realistic Indian customers
│   │   ├── seedAttribution.ts     ← Campaign attribution seeder
│   │   ├── seedCarts.ts           ← Cart data seeder
│   │   └── simulatePurchase.ts    ← Purchase simulation script
│   ├── src/
│   │   ├── index.ts               ← App entry: Hono setup + bootstrap
│   │   ├── ai/
│   │   │   ├── GeminiClient.ts    ← Gemini API wrapper + local embeddings
│   │   │   ├── SegmentBuilder.ts  ← NL → filter rules via Gemini
│   │   │   ├── CampaignWriter.ts  ← AI message variant generator
│   │   │   ├── CampaignAgent.ts   ← Multi-step agentic workflow (SSE)
│   │   │   ├── InsightsEngine.ts  ← Post-campaign AI analysis + pgvector write
│   │   │   └── RagEngine.ts       ← Vector similarity search + Gemini chat
│   │   ├── lib/
│   │   │   ├── prisma.ts          ← Prisma singleton client
│   │   │   └── redis.ts           ← Redis connection factory
│   │   ├── middleware/
│   │   │   └── auth.ts            ← JWT sign/verify + Hono middleware
│   │   ├── queues/
│   │   │   ├── queues.ts          ← 5 BullMQ queue definitions + types
│   │   │   └── workers/
│   │   │       ├── index.ts       ← Worker bootstrap + startup health job
│   │   │       ├── dispatchWorker.ts ← Fan-out campaign → per-customer jobs
│   │   │       ├── channelWorker.ts  ← Real + simulated email/WhatsApp send
│   │   │       ├── healthWorker.ts   ← RFM score recomputation
│   │   │       └── insightsWorker.ts ← Triggers AI insights generation
│   │   ├── routes/
│   │   │   ├── auth.ts            ← Login, register, /me
│   │   │   ├── customers.ts       ← CRUD + paginated list + stats
│   │   │   ├── orders.ts          ← CRUD + paginated list
│   │   │   ├── carts.ts           ← Abandoned cart list + trigger agent
│   │   │   ├── segments.ts        ← Segment CRUD + preview + compute
│   │   │   ├── campaigns.ts       ← Campaign lifecycle + stats
│   │   │   ├── ai.ts              ← AI endpoints (segment, write, agent, RAG)
│   │   │   ├── analytics.ts       ← Dashboard KPIs + trends + health dist
│   │   │   ├── callbacks.ts       ← Delivery event webhook ingestion
│   │   │   └── tracking.ts        ← Email open pixel + click redirect
│   │   ├── scheduler/
│   │   │   └── index.ts           ← 3 cron jobs (monthly/5min/4hr)
│   │   ├── services/
│   │   │   ├── SegmentEngine.ts   ← JSON filter rules → Prisma WHERE
│   │   │   ├── EmailService.ts    ← Nodemailer SMTP wrapper
│   │   │   └── WhatsAppService.ts ← Twilio WhatsApp wrapper
│   │   └── types/
│   │       └── index.ts           ← All shared TypeScript types (272 lines)
│   ├── Dockerfile.dev
│   ├── start.sh                   ← Docker startup: push schema + seed + run
│   ├── package.json
│   └── tsconfig.json
│
└── xeno-crm-frontend/
    ├── src/
    │   ├── main.tsx               ← React root + QueryClient setup
    │   ├── App.tsx                ← Router + ProtectedRoute
    │   ├── index.css              ← Design system (TailwindCSS utilities)
    │   ├── components/
    │   │   ├── CustomerFormModal.tsx  ← Create/Edit customer form
    │   │   └── layout/
    │   │       ├── Layout.tsx     ← App shell wrapper
    │   │       └── Sidebar.tsx    ← Glassmorphism icon sidebar (177 lines)
    │   ├── pages/
    │   │   ├── Login.tsx          ← Dark glassmorphism login page
    │   │   ├── Dashboard.tsx      ← 8 KPI cards + charts
    │   │   ├── Customers.tsx      ← Paginated table + health badges + CRUD
    │   │   ├── Orders.tsx         ← Order list + status + campaign attribution
    │   │   ├── AbandonedCarts.tsx ← Cart table + nudge + manual trigger
    │   │   ├── Segments.tsx       ← Visual filter builder + AI + preview
    │   │   ├── Campaigns.tsx      ← 3-step wizard + list + detail + funnel
    │   │   ├── AIAgent.tsx        ← Multi-step agent + SSE + approve flow
    │   │   ├── Analytics.tsx      ← Trend charts + campaign comparison
    │   │   ├── Intelligence.tsx   ← RAG streaming chat
    │   │   └── Settings.tsx       ← Account + scheduler + AI config info
    │   ├── lib/
    │   │   ├── api.ts             ← Fetch wrapper with JWT + 401 handler
    │   │   └── utils.ts           ← Currency, date, % formatters + CSS helpers
    │   ├── stores/
    │   │   └── authStore.ts       ← Zustand auth store (token + user)
    │   └── types/
    │       └── index.ts           ← Shared TypeScript types (295 lines, mirrors backend)
    ├── vite.config.ts             ← Vite proxy /api → localhost:3000
    ├── tailwind.config.js
    ├── vercel.json                ← Vercel deployment config
    └── package.json
```

---

## 4. TECH STACK — COMPLETE

### Backend
| Technology | Version | Purpose |
|---|---|---|
| **Hono** | ^4.6.14 | Ultrafast web framework (runs on Node.js via @hono/node-server) |
| **TypeScript** | ^5.7.2 | Full type safety throughout |
| **Prisma** | 6.19.3 | Type-safe ORM for PostgreSQL |
| **PostgreSQL** | any | Primary database with pgvector extension |
| **pgvector** | via Prisma extension | 384-dimensional vector storage for RAG |
| **BullMQ** | ^5.34.8 | Distributed queue system (Redis-backed) |
| **ioredis** | ^5.4.2 | Redis client (Upstash TLS compatible) |
| **node-cron** | ^3.0.3 | Cron scheduler for recurring jobs |
| **@google/generative-ai** | ^0.21.0 | Google Gemini API SDK |
| **@xenova/transformers** | ^2.17.2 | Local ML embedding inference (no API cost) |
| **Nodemailer** | ^8.0.11 | SMTP email delivery |
| **Twilio** | ^6.0.2 | WhatsApp/SMS delivery |
| **bcryptjs** | ^2.4.3 | Password hashing (cost factor 10) |
| **jsonwebtoken** | ^9.0.2 | JWT signing and verification |
| **Zod** | ^3.24.1 | Runtime input validation |
| **@faker-js/faker** | ^8.4.1 | Realistic fake data for seeding |
| **tsx** | ^4.19.2 | TypeScript execution for dev/seed |

### Frontend
| Technology | Version | Purpose |
|---|---|---|
| **React** | ^18.3.1 | UI library |
| **Vite** | ^6.0.5 | Build tool + dev server + proxy |
| **TypeScript** | ^5.7.2 | Type safety |
| **React Router** | ^7.1.1 | Client-side routing |
| **TailwindCSS** | ^3.4.17 | Utility-first CSS framework |
| **@tanstack/react-query** | ^5.62.16 | Server state management + caching |
| **Zustand** | ^5.0.3 | Client state management (auth) |
| **Recharts** | ^2.14.1 | Data visualization / charts |
| **Framer Motion** | ^11.15.0 | Animations and transitions |
| **lucide-react** | ^0.468.0 | Icon library |
| **react-markdown** | ^10.1.0 | Render markdown in RAG chat responses |

---

## 5. DATABASE SCHEMA — FULL DETAIL

File: `prisma/schema.prisma` (384 lines)

### 5.1 Auth

**`User` model** — Platform users (marketers/admins)
- `id` (CUID), `email` (unique), `passwordHash`, `name`
- `role`: `ADMIN | MARKETER` (default: MARKETER)
- Timestamps: `createdAt`, `updatedAt`

### 5.2 Customer

**`Customer` model** — The core CRM entity
- Identity: `firstName`, `lastName`, `email` (unique), `phone?`, `gender?`
- Location: `city?`, `state?`
- Shopping: `preferredCategory?`, `tags[]` (e.g., "vip", "new_user")
- **RFM Metrics** (auto-computed):
  - `totalSpend` (Float) — lifetime spend in INR
  - `orderCount` (Int)
  - `avgOrderValue` (Float)
  - `lastOrderDate` (DateTime?)
  - `daysSinceLastOrder` (Int?) — recomputed every 5 minutes by health worker
- **Email Engagement**:
  - `emailOpenRate` (Float 0–1)
  - `emailClickRate` (Float 0–1)
- **Customer 360 Health Score**:
  - `healthScore` (Int 0–100) — computed from RFM + engagement
  - `healthLabel` (Enum: HIGHLY_LOYAL | ACTIVE | AT_RISK | CHURN_RISK)
- **Relations**: orders, carts, segmentMemberships, campaignLogs
- **Indexes**: `lastOrderDate`, `totalSpend`, `healthScore`, `healthLabel`, `city`

**`HealthLabel` enum**: `HIGHLY_LOYAL | ACTIVE | AT_RISK | CHURN_RISK`
**`Gender` enum**: `MALE | FEMALE | OTHER`

### 5.3 Orders

**`Order` model** — Purchase records
- `customerId` (FK), `campaignId?` (FK, nullable — for attribution)
- `amount` (Float), `status` (OrderStatus enum)
- `items` (Json) — stored as `[{name, category, price, qty}]`
- Indexes: `customerId + createdAt`, `campaignId`, `createdAt`

**`OrderStatus` enum**: `PENDING | PROCESSING | SHIPPED | DELIVERED | CANCELLED | RETURNED`

### 5.4 Carts

**`Cart` model** — Shopping cart tracking
- `customerId` (FK), `items` (Json: `[{name, category, price, qty, image}]`)
- `totalValue` (Float), `status` (CartStatus enum)
- `lastActiveAt` — used to detect abandonment (inactive >10 min → ABANDONED)
- Indexes: `status`, `lastActiveAt`

**`CartStatus` enum**: `ACTIVE | ABANDONED | COMPLETED`

### 5.5 Segments

**`Segment` model** — Reusable customer audiences
- `name`, `description?`
- `filterRules` (Json) — structured filter rules: `{ logic: 'AND'|'OR'|'NOT', rules: [...] }`
- `customerCount` (Int) — cached count, recomputed on demand
- `isAutoScheduled` (Boolean) — if true, gets auto-campaigns every month
- `autoObjective` (String?) — e.g., "retain inactive customers"
- `preferredChannel` (Channel enum) — used for auto-campaign channel selection
- `lastComputedAt` — when the count was last recomputed

**`SegmentMembership` model** — M2M join table
- Composite PK: `[customerId, segmentId]`
- `addedAt` timestamp

### 5.6 Campaigns

**`Campaign` model** — Marketing campaigns
- `name`, `description?`, `segmentId` (FK)
- `channel` (Channel enum): EMAIL | SMS | WHATSAPP | PUSH
- `status` (CampaignStatus enum): DRAFT → SCHEDULED → RUNNING → COMPLETED/FAILED/CANCELLED
- `isAutoGenerated` (Boolean) — true if created by AI agent/scheduler
- `scheduledAt?`, `launchedAt?`, `completedAt?`
- Relations: segment, variants, logs, insights, orders, memoryRecords

**`CampaignVariant` model** — Message templates per campaign
- `label` (e.g., "Discount", "Loyalty", "Urgency", "New Arrivals")
- `angle` — brief description of the approach
- `subject?` — email subject line
- `body` — message template with `{{variables}}`
- `targetProfile?` — e.g., "price_sensitive", "high_spender", "explorer"

**`CampaignLog` model** — Per-customer delivery tracking
- `campaignId`, `customerId`, `variantId?`, `channel`
- `status` (LogStatus enum): QUEUED → SENT → DELIVERED → OPENED → READ → CLICKED → CONVERTED
- `idempotencyKey` (unique) — format: `"${campaignId}:${customerId}:${channel}"` — prevents duplicates
- `errorMessage?` — failure reason

**`DeliveryEvent` model** — Append-only event log (funnel tracking)
- `logId`, `eventType`, `idempotencyKey` (unique), `metadata?`
- `occurredAt` timestamp
- Indexes: `logId + eventType`, `occurredAt`

**`CampaignStatus` enum**: `DRAFT | SCHEDULED | RUNNING | COMPLETED | FAILED | CANCELLED`
**`Channel` enum**: `EMAIL | SMS | WHATSAPP | PUSH`
**`LogStatus` / `EventType` enums**: `QUEUED | SENT | DELIVERED | FAILED | OPENED | READ | CLICKED | CONVERTED`

### 5.7 AI Layer

**`AIInsight` model** — Post-campaign AI analysis
- `campaignId`, `summary`, `insights` (Json array), `recommendations` (Json array), `metrics` (Json)

**`MarketingMemory` model** — The RAG knowledge base
- Stores past campaign performance as structured data + 384-dim vector embedding
- Fields: `segmentDescription`, `segmentCriteria`, `channel`, `audienceSize`, `openRate`, `clickRate`, `conversionRate`, `revenueGenerated`, `performanceLabel`, `notes`
- `embedding` — pgvector field (`vector(384)`) for cosine similarity search
- Used for: AI context injection into SegmentBuilder, CampaignAgent, and RAG chat

### 5.8 Analytics

**`AnalyticsSnapshot` model** — Daily aggregated metrics
- `date` (Date, unique), `totalCustomers`, `activeCustomers`, `newCustomers`
- `campaignsSent`, `messagesSent`, `delivered`, `opened`, `clicked`, `converted`, `revenue`
- Used by Dashboard trend charts

---

## 6. BACKEND — EVERY FILE IN DETAIL

### 6.1 Entry Point: `src/index.ts`

**What it does:**
- Creates a Hono app instance
- Applies global middleware: CORS (reads `FRONTEND_URL` env var), logger, prettyJSON
- Mounts all 10 route groups:
  - `/api/auth` → authRouter
  - `/api/customers` → customersRouter
  - `/api/orders` → ordersRouter
  - `/api/segments` → segmentsRouter
  - `/api/campaigns` → campaignsRouter
  - `/api/ai` → aiRouter
  - `/api/callbacks` → callbacksRouter
  - `/api/analytics` → analyticsRouter
  - `/api/tracking` → trackingRouter
  - `/api/carts` → cartsRouter
- `bootstrap()` function:
  1. Tests DB connection (`prisma.$connect()`)
  2. Calls `initWorkers()` (non-blocking) — starts 4 BullMQ workers
  3. Calls `initScheduler()` — registers 3 cron jobs
  4. Starts HTTP server on `PORT` (default 3000)
- Global error handler returns `{ success: false, error: msg }` with 500
- 404 handler returns `{ success: false, error: 'Not found' }` with 404

---

### 6.2 Authentication: `src/middleware/auth.ts` + `src/routes/auth.ts`

**`auth.ts` (middleware):**
- `JWT_SECRET` from env (fallback: `'dev_secret_change_me'`)
- `signToken(payload)` — signs JWT with 7-day expiry (configurable via `JWT_EXPIRES_IN`)
- `verifyToken(token)` — synchronous JWT verification, returns `JWTPayload`
- `authMiddleware` — reads `Authorization: Bearer <token>` header, calls `verifyToken`, sets `c.set('user', payload)`, calls `next()`. Returns 401 on missing/invalid token.

**`auth.ts` (routes):**
- `POST /api/auth/login`
  - Validates body with `loginSchema` (Zod: email + password min 6)
  - Finds user by email, compares bcrypt hash
  - Signs JWT, returns `{ token, user: { id, email, name, role } }`
- `POST /api/auth/register`
  - Validates with `registerSchema` (email + password + name + role default MARKETER)
  - Checks email uniqueness (returns 409 if exists)
  - Hashes password with bcrypt (cost 10)
  - Creates user, signs JWT, returns 201
- `GET /api/auth/me`
  - Manually reads Authorization header (note: does NOT use `authMiddleware`)
  - Verifies token, fetches user from DB, returns user object

---

### 6.3 Customer Routes: `src/routes/customers.ts`

All routes protected by `authMiddleware`.

- `GET /api/customers` — Paginated, filterable, sortable list
  - Query params: `page`, `pageSize` (default 20), `search` (name/email/phone), `healthLabel`, `city`, `sortBy` (createdAt/totalSpend/orderCount/healthScore/lastOrderDate/daysSinceLastOrder), `sortDir`
  - Filters out `cart_test_*` emails (internal test accounts)
  - Returns `{ data, pagination: { total, page, pageSize, totalPages } }`

- `GET /api/customers/:id` — Full 360° customer profile
  - Includes: last 20 orders, segment memberships (with segment names), last 10 campaign logs with events and campaign names

- `GET /api/customers/stats/overview` — Aggregate statistics
  - Total count, per health-label breakdown (count + avg spend + avg score), overall avg spend, avg order count, total revenue

- `POST /api/customers` — Create customer
  - Sets defaults: `healthScore: 50`, `healthLabel: 'ACTIVE'`, `tags: ['new_user']`

- `PATCH /api/customers/:id` — Update customer fields (name, email, phone, city, state, preferredCategory)

---

### 6.4 Order Routes: `src/routes/orders.ts`

All routes protected by `authMiddleware`.

- `GET /api/orders` — Paginated list with search (by customer name/email) + status filter
  - Includes: customer name/email, campaign name (attribution)

- `GET /api/orders/:id` — Single order with full customer + campaign data

- `POST /api/orders` — Create order (runs in `$transaction`)
  1. Creates `Order` record
  2. Fetches current customer stats
  3. Calculates new `totalSpend`, `orderCount`, `avgOrderValue`
  4. Boosts `healthScore` by 20 points (capped at 100)
  5. Updates `healthLabel` if threshold crossed (≥80 → HIGHLY_LOYAL, ≥50 → ACTIVE)
  6. Updates customer atomically
  - Returns created order (201)

---

### 6.5 Cart Routes: `src/routes/carts.ts`

Does NOT use `authMiddleware` (public routes for internal use).

- `POST /api/carts/trigger-agent` — Manually triggers `checkAbandonedCarts()` from the scheduler
- `GET /api/carts/abandoned` — Returns all carts with `status: ABANDONED`, ordered by `lastActiveAt` desc, includes customer name/email/phone
- `GET /api/carts/history/:customerId` — Returns completed carts for a specific customer

---

### 6.6 Segment Routes: `src/routes/segments.ts`

All routes protected by `authMiddleware`.

- `GET /api/segments` — All segments ordered by `createdAt` desc

- `GET /api/segments/:id` — Single segment with last 5 associated campaigns

- `POST /api/segments/preview` — Real-time preview (no save)
  - Takes `filterRules` in body, returns `{ count, sample: [...5 customers] }`

- `POST /api/segments` — Create segment
  - Validates with Zod schema (name, description, filterRules with recursive Zod lazy validation, isAutoScheduled, autoObjective, preferredChannel)
  - Computes initial `customerCount` via `SegmentEngine.preview()`
  - Saves with `lastComputedAt: now`

- `POST /api/segments/:id/compute` — Recompute customer count
  - Re-runs `SegmentEngine.preview()`, updates count + `lastComputedAt`
  - Returns updated segment + preview sample

- `PUT /api/segments/:id` — Update segment (partial: only changed fields)
  - If `filterRules` changed, recomputes count

- `DELETE /api/segments/:id` — Hard delete

---

### 6.7 Campaign Routes: `src/routes/campaigns.ts`

All routes protected by `authMiddleware`.

- `GET /api/campaigns` — All campaigns with segment info, variants, and log count
- `GET /api/campaigns/:id` — Full campaign detail with segment, variants, latest AI insight, last 50 logs (with customer info + events), and computed stats
- `GET /api/campaigns/:id/stats` — Just the stats object (see `getCampaignStats()` below)
- `GET /api/campaigns/:id/orders` — All orders attributed to this campaign

- `POST /api/campaigns` — Create campaign (DRAFT or SCHEDULED)
  - Validates with Zod: name, description, segmentId, channel, variants (min 1), scheduledAt?
  - Verifies segment exists
  - Creates campaign + variants in one Prisma create

- `POST /api/campaigns/:id/launch` — Launch campaign
  1. Verifies campaign is in DRAFT or SCHEDULED state
  2. Calls `SegmentEngine.compute()` to get matching customers
  3. Returns 400 if 0 customers match
  4. Updates campaign status to RUNNING
  5. Adds job to `campaignDispatchQueue` with `{ campaignId, customerIds, channel, variantIds }`
  6. Returns audience size

- `POST /api/campaigns/:id/cancel` — Cancel running campaign
  1. Updates campaign status to CANCELLED
  2. Deletes all QUEUED logs (prevents further processing)

**`getCampaignStats(campaignId)`** (helper function):
- Counts total logs, groups by status
- Fetches all delivery events, counts by type
- Returns: `{ total, queued, sent, delivered, failed, opened, clicked, converted, deliveryRate, openRate, clickRate, conversionRate }`

---

### 6.8 AI Routes: `src/routes/ai.ts`

All routes protected by `authMiddleware`.

- `POST /api/ai/chat` — RAG streaming chat
  - Takes `{ query, history }` (Gemini chat history format)
  - Calls `chatWithRag()`, streams text chunks back using Hono's `streamText()`

- `POST /api/ai/build-segment` — Natural language → filter rules
  - Takes `{ prompt }` (e.g., "customers who haven't bought in 60 days")
  - Gets `memoryContext` from top-5 past campaigns
  - Calls `buildSegmentFromNL()` → Gemini returns structured JSON
  - Runs `SegmentEngine.preview()` on result
  - Returns: `{ filterRules, segmentName, segmentDescription, explanation, previewCount, sample }`
  - Handles 429 rate limit errors gracefully

- `POST /api/ai/write-campaign` — AI message variant generation
  - Takes `{ objective, channel, segmentId? }`
  - Fetches segment description if segmentId provided
  - Calls `generateCampaignVariants()` → returns 4 variants

- `GET /api/ai/run-agent` — Multi-step AI campaign agent (SSE streaming)
  - Takes `?goal=` query param
  - Calls `runCampaignAgent()` which emits step events
  - Each step is streamed as `event: step` with JSON data
  - Final result is streamed as `event: complete`
  - Errors streamed as `event: error`

- `POST /api/ai/approve-agent` — Approve agent draft → create real segment + campaign
  - Takes: `{ segmentName, segmentDescription, filterRules, campaignName, channel, variants }`
  - Creates segment with customer count
  - Creates campaign with all variants
  - Runs `SegmentEngine.compute()`, queues dispatch job
  - Returns: `{ segment, campaign, audienceSize }`

- `GET /api/ai/insights/:campaignId` — Fetch latest AI insight for a campaign

- `GET /api/ai/memory` — Top 10 marketing memories ordered by conversion rate

---

### 6.9 Analytics Routes: `src/routes/analytics.ts`

All routes protected by `authMiddleware`.

- `GET /api/analytics/overview` — Dashboard KPIs
  - Aggregates from `Customer.groupBy(healthLabel)` → total customers, active (HIGHLY_LOYAL + ACTIVE), churn risk, at-risk, total revenue
  - Aggregates from `Campaign.groupBy(status)` → total campaigns, active (RUNNING)
  - Reads last 7 `AnalyticsSnapshot` records for message metrics
  - Returns: `{ totalCustomers, activeCustomers, inactiveCustomers, churnRiskCustomers, atRiskCustomers, totalCampaigns, activeCampaigns, totalRevenue, avgOpenRate, avgClickRate, avgConversionRate }`

- `GET /api/analytics/trends?days=30` — Daily time-series data from `AnalyticsSnapshot`

- `GET /api/analytics/campaigns` — Campaign performance comparison
  - Fetches last 20 COMPLETED or RUNNING campaigns
  - For each campaign: counts delivery events, computes open/click/conversion rates
  - Returns campaigns with embedded `stats` objects

- `GET /api/analytics/segments` — Segment performance from `MarketingMemory`
  - Ordered by `conversionRate` desc
  - Includes linked campaign name/channel

- `GET /api/analytics/health-distribution` — Customer health breakdown
  - Groups by `healthLabel`, returns count + avg healthScore + avg totalSpend per label

---

### 6.10 Callbacks Route: `src/routes/callbacks.ts`

No auth required (internal service endpoint).

- `POST /api/callbacks/delivery` — Ingest delivery event webhook
  - Takes `{ logId, eventType, idempotencyKey, metadata? }`
  - Creates `DeliveryEvent` (idempotent via unique constraint — returns 200 on P2002 duplicate)
  - Updates `CampaignLog.status` to the event type
  - Used for webhooks from external delivery providers

---

### 6.11 Tracking Routes: `src/routes/tracking.ts`

No auth required (publicly accessible from email links).

- `GET /api/tracking/open/:logId` — Email open tracking pixel
  - Returns 1×1 transparent GIF (`Content-Type: image/gif`, `Cache-Control: no-store`)
  - Updates `CampaignLog.status` to OPENED (if not already OPENED/CLICKED/CONVERTED)
  - Creates `DeliveryEvent` with type OPENED and key `"${idempotencyKey}:real:opened"`
  - Ignores duplicate events (`.catch(() => {})`)

- `GET /api/tracking/click/:logId?url=` — Click tracking redirect
  - Updates `CampaignLog.status` to CLICKED (if not already CLICKED/CONVERTED)
  - Creates `DeliveryEvent` with type CLICKED
  - Redirects to `?url=` param (default: `http://localhost:5173`)

---

### 6.12 Segment Engine: `src/services/SegmentEngine.ts`

This is the **core business logic** of the platform. 252 lines, zero raw SQL.

**How it works:**
- Translates `FilterGroup` JSON into Prisma `CustomerWhereInput`
- `buildCondition(rule: FilterRule)` — maps a single rule to a Prisma condition
- `buildWhereClause(group: FilterGroup)` — recursively builds AND/OR/NOT clauses

**Supported filter fields and operators:**
| Field | Type | Operators |
|---|---|---|
| `daysSinceLastOrder` | number | eq, neq, gt, gte, lt, lte |
| `totalSpend` | number | eq, gt, gte, lt, lte |
| `orderCount` | number | eq, gt, gte, lt, lte |
| `avgOrderValue` | number | gt, gte, lt, lte |
| `emailOpenRate` | number (0-1) | gt, gte, lt, lte (auto-converts % to decimal) |
| `emailClickRate` | number (0-1) | gt, gte, lt, lte |
| `healthScore` | number (0-100) | eq, gt, gte, lt, lte |
| `healthLabel` | enum | eq, neq, in, not_in |
| `city` | string | eq, neq, in, not_in, contains (all case-insensitive) |
| `state` | string | eq, in (case-insensitive) |
| `gender` | enum | eq, neq (auto-uppercased) |
| `preferredCategory` | string | eq, in, neq (case-insensitive) |
| `tags` | string array | has, not_in |

**Filter logic:**
- `AND` → `{ AND: conditions }`
- `OR` → `{ OR: conditions }`
- `NOT` → `{ NOT: { AND: conditions } }`
- Nested groups supported recursively

**Exported methods:**
- `SegmentEngine.compute(filterRules)` — returns full customer list (for dispatch), ordered by `healthScore` desc
- `SegmentEngine.preview(filterRules)` — returns `{ count, sample: [...5 customers] }` (for live UI)
- `SegmentEngine.buildWhere(filterRules)` — returns raw Prisma WHERE clause

---

### 6.13 Email Service: `src/services/EmailService.ts`

- Uses Nodemailer with SMTP transport
- SMTP config from env: `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`
- `sendEmail(to, subject, html)` — static method
  - Skips `@example.com` addresses (demo accounts)
  - Skips if SMTP credentials not configured
  - Sends HTML email with from address `SMTP_FROM` (default: `"XENO CRM" <noreply@xeno.local>`)
  - Returns `true` on success, `false` on skip, throws on error

---

### 6.14 WhatsApp Service: `src/services/WhatsAppService.ts`

- Uses Twilio SDK with `TWILIO_ACCOUNT_SID` + `TWILIO_AUTH_TOKEN`
- `sendMessage(toPhone, body)` — static method
  - Skips fake numbers starting with `+100000` or `+910000000000`
  - Skips if Twilio credentials not configured
  - Formats numbers as `whatsapp:+XXXXXXXXXXX`
  - Cleans phone: strips spaces, dashes, parentheses
  - Returns `true` on success, `false` on skip, throws on error

---

### 6.15 BullMQ Queues: `src/queues/queues.ts`

Defines 5 queues with retry/backoff policies:

| Queue Name | Attempts | Backoff | removeOnComplete | removeOnFail |
|---|---|---|---|---|
| `campaign_dispatch` | 3 | exponential 2000ms | 100 jobs | 50 jobs |
| `channel_send` | 3 | exponential 1000ms | 500 jobs | 100 jobs |
| `callback_process` | 5 | exponential 500ms | 1000 jobs | 200 jobs |
| `insights_generate` | 2 | fixed 5000ms | 50 jobs | 20 jobs |
| `health_compute` | 2 | fixed 10000ms | 10 jobs | 5 jobs |

Redis connections created via `createRedisConnection()` factory (required by BullMQ v5 to prevent blocking).

**Job interfaces defined:**
- `CampaignDispatchJob`: `{ campaignId, customerIds[], channel, variantIds[] }`
- `ChannelSendJob`: `{ logId, customerId, campaignId, channel, variantId?, message, subject?, idempotencyKey }`
- `CallbackJob`: `{ logId, eventType, idempotencyKey, metadata? }`
- `InsightsJob`: `{ campaignId }`
- `HealthComputeJob`: `{ customerIds? }` — empty = compute all

---

### 6.16 Dispatch Worker: `src/queues/workers/dispatchWorker.ts`

**Purpose:** Fan-out campaign → per-customer channel send jobs

**Process:**
1. Receives `CampaignDispatchJob`
2. Loads all campaign variants from DB
3. Throws if no variants found
4. Loads all customer profiles (id, name, email, phone, spend, healthLabel, etc.)
5. For each customer:
   - Calls `assignVariant()` to pick the best message variant
   - Creates `idempotencyKey = "${campaignId}:${customer.id}:${channel}"`
   - Creates `CampaignLog` record (catches P2002 duplicate → skips gracefully)
   - Interpolates message template with customer data
   - Pushes send job to channelJobs array
6. Bulk-queues all send jobs via `channelSendQueue.addBulk()`
7. Updates campaign status to RUNNING

**`assignVariant()` logic:**
- Profile = `high_spender` if `totalSpend > 20000` OR `healthLabel === 'HIGHLY_LOYAL'`
- Profile = `price_sensitive` if `healthLabel === 'AT_RISK'` or `'CHURN_RISK'`
- Profile = `explorer` otherwise
- Finds first variant with matching `targetProfile`
- Falls back to random variant if no match

**`interpolateTemplate()` — supported variables:**
- `{{first_name}}`, `{{last_name}}`
- `{{last_order_date}}` (formatted as "2 January 2024" in en-IN)
- `{{total_spend}}` (formatted as "₹1,00,000")
- `{{avg_order_value}}` (formatted as "₹5,000")
- `{{preferred_category}}` (fallback: "our latest collection")
- `{{city}}` (fallback: "your city")
- `{{order_count}}`

**Concurrency:** 2 jobs at a time

---

### 6.17 Channel Worker: `src/queues/workers/channelWorker.ts`

**Purpose:** Actual message delivery (real or simulated)

**Process:**
1. Receives `ChannelSendJob`
2. Fetches `CampaignLog` with customer, variant, campaign — returns early if deleted (cancelled campaign)
3. Checks if campaign is CANCELLED — skips gracefully
4. Simulates network delay (EMAIL: 500-2000ms, SMS: 200-800ms, WHATSAPP: 300-1200ms, PUSH: 100-500ms)
5. Updates log status to SENT, creates SENT event

**Real email delivery** (if channel=EMAIL and NOT `@example.com`):
- Injects tracking pixel: `<img src="${baseUrl}/api/tracking/open/${logId}" ...>`
- Adds tracked click link: `<a href="${baseUrl}/api/tracking/click/${logId}?url=...">Click here to shop now</a>`
- Calls `EmailService.sendEmail()`
- On success: marks DELIVERED, creates DELIVERED event, triggers completion check
- On failure: marks FAILED, creates FAILED event

**Real WhatsApp delivery** (if channel=WHATSAPP and NOT `@example.com`):
- Appends click tracking URL to message
- Calls `WhatsAppService.sendMessage()`
- Same success/failure handling

**Simulated delivery** (demo `@example.com` accounts):
- 92% delivery rate (8% fail with "carrier rejected")
- `simulateEngagementAsync()` runs asynchronously:
  - 45% chance: OPENED within 2-30s
  - 80% of opens: READ within 1-10s
  - 25% of opens: CLICKED within 2-15s
  - 15% of clicks: CONVERTED within 5-60s
  - On conversion: creates real `Order` + updates customer RFM metrics in a `$transaction`

**`checkCampaignCompletion()`:**
- Counts total logs and pending (QUEUED/SENT) logs
- If all logs processed: marks campaign COMPLETED, queues `insights_generate` job (2s delay)

**Concurrency:** 5 jobs at a time

---

### 6.18 Health Worker: `src/queues/workers/healthWorker.ts`

**Purpose:** Compute and store Customer 360 health scores

**RFM Scoring Algorithm (100 points total):**

| Dimension | Metric | Max Points | Thresholds |
|---|---|---|---|
| Recency | `daysSinceLastOrder` | 25 | ≤15d→25, ≤30d→20, ≤60d→15, ≤90d→10, ≤180d→5 |
| Frequency | `orderCount` | 25 | ≥20→25, ≥10→20, ≥5→15, ≥3→10, ≥1→5 |
| Monetary | `totalSpend` (INR) | 25 | ≥50k→25, ≥20k→20, ≥10k→15, ≥5k→10, ≥1k→5 |
| Engagement | avg(emailOpenRate, emailClickRate) | 25 | ≥0.6→25, ≥0.4→20, ≥0.25→15, ≥0.1→10, else→5 |

**Health Label mapping:**
- Score ≥ 80 → `HIGHLY_LOYAL`
- Score ≥ 60 → `ACTIVE`
- Score ≥ 40 → `AT_RISK`
- Score < 40 → `CHURN_RISK`

**Process:**
1. Loads all customers (or specific IDs if provided)
2. Computes `daysSinceLastOrder` from `lastOrderDate` (milliseconds → days)
3. Runs `computeHealthScore()` for each customer
4. Updates `healthScore`, `healthLabel`, and `daysSinceLastOrder` in DB
5. Concurrency: 3 jobs at a time

---

### 6.19 Insights Worker: `src/queues/workers/insightsWorker.ts`

- Minimal wrapper: receives `{ campaignId }`, calls `generateCampaignInsights()`
- Concurrency: 2 jobs at a time

---

### 6.20 Workers Bootstrap: `src/queues/workers/index.ts`

- Imports all 4 workers (auto-starts them on import)
- Logs startup confirmation for all 4 queue names
- Queues an initial `startup-health-compute` job with a 5-second delay (allows DB to be ready)
- Uses `jobId` for deduplication so restart doesn't double-queue

---

### 6.21 Scheduler: `src/scheduler/index.ts`

Three cron jobs registered via `node-cron`:

**1. Monthly Auto-Campaign** — `0 9 1 * *` (1st of month @ 9 AM IST)
- Finds all segments with `isAutoScheduled: true`
- For each: computes current members, updates segment count, generates AI message variants via `generateCampaignVariants()`, creates campaign + variants in DB, queues dispatch job
- Campaign name format: `"Auto: {segmentName} — {month} {year}"`

**2. Health Score Recomputation** — `*/5 * * * *` (every 5 minutes, test mode)
- Adds a `health_compute` job with unique `jobId` to prevent stacking

**3. Abandoned Cart Detection** — `0 */4 * * *` (every 4 hours)
- Calls `checkAbandonedCarts()` (also exposed via `/api/carts/trigger-agent`)

**`checkAbandonedCarts()`:**
- Finds all ACTIVE carts with `lastActiveAt` < 10 minutes ago
- Bulk-updates their status to ABANDONED
- Logs nudge simulation message for each (real nudge integration is a future feature)

---

### 6.22 AI Layer — Gemini Client: `src/ai/GeminiClient.ts`

- `generateStructured<T>(prompt, schema, modelName?)` — calls Gemini with `responseMimeType: 'application/json'` and a JSON schema for structured output enforcement, parses and returns typed result
- `generateEmbedding(text)` — generates 384-dimensional text embeddings using **locally-run** `Xenova/all-MiniLM-L6-v2` model via `@xenova/transformers`
  - Lazy-initializes the pipeline on first call (`embedder` is cached)
  - Uses mean pooling + normalization
  - No external API cost for embeddings
- Default model: `'gemini-3.5-flash'`

---

### 6.23 AI Layer — Segment Builder: `src/ai/SegmentBuilder.ts`

- `buildSegmentFromNL(prompt, memoryContext)` — converts natural-language segment description to structured filter rules
  - System prompt explains all 13 available fields and 10 operators
  - Injects historical memory context (top-5 past campaigns by conversion rate) as context
  - Returns: `{ segmentName, segmentDescription, explanation, filterRules }`

- `getMemoryContext()` — fetches top-5 MarketingMemory records, formats as text bullets showing: segment description, channel, open/click/conversion rates, performance label, notes

---

### 6.24 AI Layer — Campaign Writer: `src/ai/CampaignWriter.ts`

- `generateCampaignVariants({ objective, channel, segmentDescription, segmentSize, brandName? })` — generates 4 message variants in one Gemini call
- Channel-specific guidelines:
  - EMAIL: 3-5 sentences, clear CTA, HTML-friendly, include subject line
  - SMS: ≤160 chars, no subject, short link `[LINK]`
  - WHATSAPP: 2-3 sentences, conversational, can use emojis
  - PUSH: 1 sentence max (80 chars), very punchy
- 4 variant angles: Discount/Offer, Loyalty/VIP, Urgency/FOMO, Personalized/New Arrivals
- Copy guidelines: Indian English (₹, lakhs), template variables, punchy D2C style
- Returns: `{ variants: [...], recommendedVariantLabel, strategyNote }`

---

### 6.25 AI Layer — Campaign Agent: `src/ai/CampaignAgent.ts`

**Multi-step autonomous agent with SSE event streaming.**

The agent runs these 6 steps in sequence, emitting an SSE event for each:

| Step | Name | What it does |
|---|---|---|
| 1 | `analyze` | Queries DB: total customers, health distribution, top 5 cities, last 3 completed campaigns |
| 2 | `memory` | Fetches top-5 historical campaign memories via `getMemoryContext()` |
| 3 | `plan` | One Gemini call returns: analysis (insight, targetCohort, rationale), segment definition (name + description + filterRules), campaign (name, objective, channel, channelReason), explainability (recommendation, confidence 0-1, reasoning[], alternatives[]) |
| 4 | `segment` | Runs `SegmentEngine.preview()` on AI-generated filterRules |
| 5 | `message` | Calls `generateCampaignVariants()` for the planned channel |
| 6 | `draft` | Assembles complete result |

**Return type `AIAgentResult`:**
- `steps[]` — all step objects
- `campaignDraft` — complete campaign with segment info + filter rules + variants (for human review)
- `explainability` — AI reasoning with confidence score, evidence, alternatives considered

The agent does NOT write to DB — it only returns a draft. The user must call `POST /api/ai/approve-agent` to create the real records and launch.

---

### 6.26 AI Layer — Insights Engine: `src/ai/InsightsEngine.ts`

**Triggered automatically after every campaign completes.**

**Process:**
1. Loads campaign with full logs + events + variants
2. Counts events per type across all logs
3. Computes metrics: `{ total, delivered, opened, clicked, converted, failed, deliveryRate, openRate, clickRate, conversionRate }`
4. Builds per-variant breakdown with open/click/conversion rates
5. Sends prompt to Gemini with: campaign name, segment, channel, metrics, variant performance, and Indian e-commerce industry benchmarks (open 18-25%, click 2-5%, conversion 2-4%)
6. Gets back: `{ summary, insights[], recommendations[], variantAnalysis[] }`
7. Saves to `AIInsight` table
8. Generates text embedding of the full campaign summary
9. Inserts into `MarketingMemory` via raw SQL (required for pgvector `::vector` cast)
   - Stores: segment criteria, channel, metrics, performance label (high/medium/low based on conversionRate thresholds: >12% = high, >6% = medium)

---

### 6.27 AI Layer — RAG Engine: `src/ai/RagEngine.ts`

**Purpose:** Grounded marketing intelligence chat.

**How it works:**
1. Generates 384-dim embedding for user's query
2. Runs vector similarity search on `marketing_memory` table using cosine distance (`<=>` operator via pgvector)
3. Retrieves top-5 most relevant past campaign records
4. Constructs context string with: segment description, channel, audience size, open/click/conversion rates, revenue, notes
5. Initializes Gemini chat with system prompt:
   - "You are the XENO Marketing Intelligence Agent"
   - Instructs to be data-driven, reference exact metrics, estimate business impact, use markdown
   - Context injected as system instruction
6. Sends query + history to Gemini, returns streaming response

Chat history format: `[{ role: 'user'|'model', parts: [{ text: '...' }] }]`

---

### 6.28 Redis: `src/lib/redis.ts`

- Exports singleton `redis` client (connected to `REDIS_URL` env var, default: `redis://localhost:6379`)
- Exports `createRedisConnection()` factory:
  - Parses URL using built-in `URL` class
  - Extracts: host, port, username, password
  - Enables TLS when protocol is `rediss://` (with `rejectUnauthorized: false` for Upstash compatibility)
  - Sets `maxRetriesPerRequest: null` (required by BullMQ v5 to prevent blocking)

---

### 6.29 Database Seed: `prisma/seed.ts`

Generates a realistic Indian e-commerce dataset:
- **Users**: Creates admin (`admin@xeno.com`/`admin123`) and demo marketer accounts
- **Customers**: 1000 customers with:
  - Weighted Indian city/state distribution (Mumbai 15%, Delhi 14%, Bangalore 13%, etc.)
  - 8 product categories: Shoes, Clothing, Electronics, Books, Home & Kitchen, Beauty, Sports, Accessories
  - Realistic product names per category
  - RFM metrics computed via the same `computeHealthScore()` function used in production
  - Email open/click rates sampled realistically
  - Tags: vip, new_user, seasonal, discount_seeker, brand_loyal
- **Orders**: Multiple orders per customer with realistic Indian product names and prices
- **Segments**: Pre-built sample segments (e.g., "High-value inactive customers", "At-risk shoe buyers in Chennai")
- **Carts**: Active and abandoned carts

---

### 6.30 Docker Setup

**`Dockerfile.dev`:**
- Base: `node:22-bookworm-slim`
- Installs: Python3, make, g++, openssl (required for Prisma binary)
- Working dir: `/app`
- Copies package.json → installs → copies source → generates Prisma client
- Makes `start.sh` executable
- Exposes port 3000

**`start.sh`:**
1. Runs `prisma db push --accept-data-loss` (applies schema)
2. Checks if DB already seeded (user count check via inline Node.js)
3. If unseeded: runs `prisma/seed.ts` (seeds 1000 customers + sample data)
4. Starts server via `tsx src/index.ts`

---

## 7. FRONTEND — EVERY FILE IN DETAIL

### 7.1 Entry Point: `src/main.tsx`

- Renders React app into `#root` DOM element
- Wraps in `React.StrictMode`
- Provides `QueryClient` with global defaults:
  - `staleTime`: 2 minutes (data stays fresh for 2 min without refetch)
  - `retry`: 2 (retries failed requests twice)
  - `refetchOnWindowFocus`: false (no refetch when tab focused)

---

### 7.2 Router: `src/App.tsx`

- Uses React Router v7 `BrowserRouter`
- `ProtectedRoute` component: checks `useAuthStore(s => s.token)`, redirects to `/login` if missing
- All app routes nested inside `ProtectedRoute > Layout`
- Routes:
  - `/login` → LoginPage (public)
  - `/` → DashboardPage
  - `/customers` → CustomersPage
  - `/orders` → OrdersPage
  - `/segments` → SegmentsPage
  - `/campaigns` → CampaignsPage
  - `/ai-agent` → AIAgentPage
  - `/intelligence` → IntelligencePage
  - `/abandoned-carts` → AbandonedCartsPage
  - `/analytics` → AnalyticsPage
  - `/settings` → SettingsPage

---

### 7.3 API Helper: `src/lib/api.ts`

Thin fetch wrapper around `VITE_API_URL/api`:
- Reads JWT token from Zustand `authStore` on every request
- Attaches `Authorization: Bearer <token>` header
- On 401: calls `useAuthStore.logout()` + redirects to `/login`
- On non-OK response: throws `Error(data.error || 'Request failed')`
- Exports: `api.get<T>()`, `api.post<T>()`, `api.put<T>()`, `api.patch<T>()`, `api.delete<T>()`

---

### 7.4 Utilities: `src/lib/utils.ts`

- `formatCurrency(amount)` → `"₹1,00,000"` (en-IN locale, INR, no decimals)
- `formatDate(date)` → `"2 Jan 2024"` (en-IN locale)
- `formatPercent(rate)` → `"45.3%"` (rate × 100, 1 decimal)
- `formatNumber(n)` → `"1,00,000"` (en-IN locale)
- `getHealthLabelClass(label)` → TailwindCSS class name (health-highly-loyal / health-active / health-at-risk / health-churn-risk)
- `getHealthLabelText(label)` → Human-readable health label
- `getCampaignStatusClass(status)` → badge class for campaign status pill

---

### 7.5 Auth Store: `src/stores/authStore.ts`

Zustand store with persistence (localStorage).
- State: `token: string | null`, `user: User | null`
- Actions: `setAuth(token, user)`, `logout()` (clears both)
- Token read synchronously by `api.ts` on every request

---

### 7.6 Sidebar: `src/components/layout/Sidebar.tsx`

- 62px-wide icon-only sidebar with glassmorphism design
- `background: rgba(15, 23, 42, 0.35)` with `backdropFilter: blur(20px)`
- Custom SVG gradient logo (teal → blue / purple → pink)
- Nav items (top group): Dashboard, Customers, Orders, Abandoned Carts, Segments, Campaigns, Analytics
- Nav items (bottom group, with "AI" badge): Intelligence, AI Agent; plus Settings
- Active state: white/15% background + teal accent bar on left edge
- AI nav items show a violet "AI" dot badge (top-right of icon)
- User avatar: gradient purple circle with initials
- Logout button: fades in on hover

---

### 7.7 Login Page: `src/pages/Login.tsx`

- Black background `#000000`
- Glassmorphism card: `rgba(18,18,22,0.65)` + `backdropFilter: blur(30px)`
- Pre-filled demo credentials: `admin@xeno.com` / `admin123`
- Custom SVG gradient logo
- Email/password inputs with icon prefix
- Error state displayed inline
- On success: stores auth + navigates to dashboard

---

### 7.8 Dashboard: `src/pages/Dashboard.tsx`

React Query data sources:
- `/analytics/overview` → 8 KPI stat cards
- `/analytics/trends?days=14` → line/area chart
- `/analytics/health-distribution` → customer health bars

**8 KPI cards:**
1. Total Customers (with active sub-count, +12% trend indicator)
2. At Risk Customers (amber icon, "Need attention")
3. Churn Risk Customers (red icon, "Act immediately")
4. Total Revenue (green, lifetime value, +8.3% trend)
5. Campaigns (violet, shows active running count)
6. Avg Open Rate (indigo, "Industry avg: 21%", Above/Below avg indicator)
7. Avg Click Rate (cyan, "Industry avg: 3%")
8. Conversion Rate (pink, per clicked message)

**Area Chart** (Recharts):
- X-axis: date (short format en-IN), Y-axis: message count
- 3 lines: Sent (indigo + gradient fill), Opened (green + gradient fill), Converted (amber, no fill)
- Empty state: "No trend data available yet"

**Customer Health Distribution:**
- Horizontal progress bars for each health label
- Colors: HIGHLY_LOYAL=#16A34A, ACTIVE=#2563EB, AT_RISK=#D97706, CHURN_RISK=#DC2626
- Shows count + percentage bar

**Quick AI Actions** — deep links to AIAgent with pre-filled goals

---

### 7.9 Customers Page: `src/pages/Customers.tsx`

- React Query: `/customers` with pagination and filters
- Live search (name/email/phone), filter by health label, city
- Sort by: totalSpend, orderCount, healthScore, createdAt (asc/desc)
- Table columns: Name/Email, Health label badge, City, Total Spend, Orders, Avg Order Value, Last Order, Days Since Order
- Shimmer loading skeleton
- "Add Customer" button → opens `CustomerFormModal`
- Click row → opens edit modal
- Polling: `refetchInterval: 10000`

**CustomerFormModal (`src/components/CustomerFormModal.tsx`)**:
- Create or edit mode
- Fields: First/Last name, Email, Phone, City, State, Gender (dropdown), Preferred Category (dropdown)
- Framer Motion slide-up animation
- Uses `useMutation` → invalidates `['customers']` query on success

---

### 7.10 Orders Page: `src/pages/Orders.tsx`

- Paginated orders list with search + status filter
- Columns: Order ID, Customer, Amount, Items (comma-separated), Campaign (attribution link), Status badge, Date
- Status badges: DELIVERED (green), PENDING (yellow), PROCESSING (blue), SHIPPED (indigo), CANCELLED (red), RETURNED (gray)
- Pagination controls

---

### 7.11 Abandoned Carts Page: `src/pages/AbandonedCarts.tsx`

- Loads `/carts/abandoned` via React Query
- Info banner explaining AI Nudge Agent behavior (4-hour automatic schedule)
- Table: Customer name/email, Cart value (highlighted orange), Items list (max 2 shown + "+N more"), Last active date
- "Send Nudge" button per row — simulates nudge (marks row as "Nudged" with green badge; does not make an API call in current implementation, marked as phase 2 feature)
- "Trigger AI Agent" button at top → calls `POST /api/carts/trigger-agent` → page reloads

---

### 7.12 Segments Page: `src/pages/Segments.tsx`

The most feature-rich data-entry page (429 lines).

**Segment list** — shows all segments with: name, description, customer count, last computed, auto-scheduled badge, preferred channel

**Visual filter builder:**
- Rule rows with 3 dropdowns: Field selector, Operator selector (changes based on field type), Value input/select
- Field types: number (gt/gte/lt/lte/eq), string (eq/contains/neq), enum (eq/neq/in with dropdown options)
- AND/OR logic toggle
- Add/remove rules dynamically
- Real-time preview: as rules change, calls `POST /api/segments/preview` (debounced via React Query), shows `N customers matched` + 5-customer sample

**AI Segment Builder (NL mode):**
- Text input for natural language description
- Calls `POST /api/ai/build-segment`
- On success: populates filter rules + shows preview
- Shows loading state, error state, rate limit message

**Create form fields:**
- Segment name (2-100 chars)
- Description
- Filter rules (visual builder or AI-generated)
- Is Auto-Scheduled toggle
- Auto objective text (if auto-scheduled)
- Preferred channel select

**Framer Motion:** animated panel for create form (`AnimatePresence`, slide-in from right)

---

### 7.13 Campaigns Page: `src/pages/Campaigns.tsx`

**3-step wizard for campaign creation:**
1. **Step 1: Setup** — Campaign name, target segment (dropdown), channel (EMAIL/SMS/WHATSAPP/PUSH), marketing objective text
2. **Step 2: AI Message** — Calls `POST /api/ai/write-campaign` with objective + channel + segmentId; shows loading state; on success moves to step 3
3. **Step 3: Review** — Displays 4 AI-generated variant cards (label, angle, subject, body); allows editing; submit creates campaign + launches it

**Campaign list:**
- Auto-refreshes every 5 seconds (`refetchInterval: 5000`)
- Shows: name, segment, channel badge, status badge, audience size, created date
- Click campaign → opens detail panel

**Campaign detail panel:**
- Auto-refreshes every 3 seconds when open
- Shows: status, channel, launch date, AI-generated badge
- Stats funnel: Total → Delivered → Opened → Clicked → Converted with rate percentages
- Variant cards list
- Launch / Cancel buttons (Launch only for DRAFT, Cancel only for RUNNING/SCHEDULED)

---

### 7.14 AI Agent Page: `src/pages/AIAgent.tsx`

392 lines. The most complex frontend page.

**Goal input:**
- Text area for marketing goal
- 5 suggested goals (one-click fill): "Increase repeat purchases...", "Win back high-value customers...", "Boost sales among at-risk shoe buyers in Chennai...", "Re-engage loyal customers...", "Prevent churn among VIP customers..."
- Reads `?goal=` URL query param on mount (for deep links from dashboard)

**Agent execution:**
- Calls `GET /api/ai/run-agent?goal=...` via EventSource (SSE)
- Receives `step` and `complete` events
- Step types: analyze, memory, plan, segment, message, draft, error
- Each step shown with icon (Loader2 spinning for 'running', CheckCircle for 'done', AlertCircle for 'error')

**`ExplainabilityPanel` component:**
- Shows AI's confidence score (0-100%)
- Shows recommendation quote
- Lists reasoning bullets
- Lists alternatives considered (with ✗ icon, showing why they were NOT chosen)

**`VariantCard` component:**
- Border-left color-coded (blue/green/amber/violet)
- Shows label, angle, subject (if email), body text
- Color coding: index 0=blue, 1=green, 2=amber, 3=violet

**Review + Approve flow:**
- After agent completes, shows full campaign draft
- Segment preview (customer count, sample list)
- All 4 variant cards
- Explainability panel
- "Approve & Launch Campaign" button → calls `POST /api/ai/approve-agent`
- "Refine Goal" button → resets to input state

---

### 7.15 Analytics Page: `src/pages/Analytics.tsx`

Multi-tab analytics dashboard with:

**Tab 1: Overview/Trends**
- Date range selector (7d/14d/30d/90d)
- Area chart: messagesSent, delivered, opened, clicked over time
- Summary stat cards: total sent, total delivered, total opened, total clicked

**Tab 2: Campaign Performance**
- Table: Campaign name, segment, channel, status, audience, open rate, click rate, conversion rate
- Data from `/analytics/campaigns`

**Tab 3: Segment Intelligence**
- Marketing memory table from `/analytics/segments`
- Shows: segment description, channel, audience size, open/click/conversion rates, revenue generated, performance label (high/medium/low)

**Tab 4: Health Distribution**
- Horizontal bar chart from `/analytics/health-distribution`
- Shows count, avg health score, avg spend per health label

---

### 7.16 Intelligence Page: `src/pages/Intelligence.tsx`

RAG-powered streaming chat interface.

**Features:**
- 4 pre-built suggestion buttons on empty state: "How did the Diwali campaign perform?", "Which segment generates the highest revenue?", etc.
- Chat history maintained in component state
- Sends full conversation history on each message (for multi-turn context)
- Uses `fetch()` with `ReadableStream` for token-by-token response streaming
- AI response rendered with `react-markdown` (supports bold, bullet points, code, etc.)
- User messages: right-aligned blue bubble
- AI messages: left-aligned gray card with markdown rendering
- Auto-scrolls to bottom (`messagesEndRef`)
- Loading state: animated typing indicator "Analyzing marketing memory..."

---

### 7.17 Settings Page: `src/pages/Settings.tsx`

Informational settings page (read-only):
- **Account** section: shows logged-in user's name, email, role (from Zustand store)
- **Monthly Auto-Scheduler** section: explains 1st-of-month @ 9 AM IST auto-campaign behavior, links to Segments page; mentions nightly health score refresh @ 2 AM IST
- **AI Configuration** section: shows AI provider (Google Gemini 1.5 Flash), active AI features (Segment Builder, Campaign Writer, Agent, Insights), Marketing Memory status — all with green "Active" badges

---

### 7.18 Vite Config: `vite.config.ts`

- Plugin: `@vitejs/plugin-react`
- Alias: `@xeno/types` → `./src/types/index.ts` (same import path used in backend)
- Dev server: port 5173, host: true
- Proxy: `/api/*` → `VITE_API_TARGET` env (default: `http://localhost:3000`)
  - This allows the frontend to call `/api/campaigns` which proxies to `http://localhost:3000/api/campaigns`
  - Eliminates CORS issues in development

---

## 8. SHARED TYPES: `src/types/index.ts`

Both codebases import from `@xeno/types` (aliased to their respective `src/types/index.ts`).

**Enums:** `UserRole`, `Gender`, `HealthLabel`, `Channel`, `CampaignStatus`, `LogStatus`, `EventType`, `OrderStatus`, `CartStatus` (frontend only)

**Filter Types:** `FilterOperator` (10 operators), `FilterRule` (`field + operator + value`), `FilterGroup` (`logic + rules[]`, recursive)

**API Wrappers:** `ApiResponse<T>`, `PaginatedResponse<T>`, `ApiError`

**Entity Types:** `User`, `AuthResponse`, `Customer`, `OrderItem`, `Order`, `Cart` (frontend), `Segment`, `SegmentPreview`, `CampaignVariant`, `Campaign`, `CampaignStats`

**AI Types:** `AISegmentResult`, `AICampaignVariant`, `AIExplainability` (recommendation + confidence + reasoning + evidence + alternatives), `AIAgentStep`, `AIAgentResult`, `AIInsight`

**Analytics Types:** `AnalyticsOverview`, `AnalyticsTrend`, `SegmentPerformance`, `MarketingMemory`

---

## 9. COMPLETE DATA FLOW: Campaign Lifecycle

```
1. USER creates a Segment (visual filter builder or AI NL → filter rules)
   └→ SegmentEngine.preview() shows live count + sample

2. USER creates a Campaign
   a. Picks segment + channel + objective
   b. AI generates 4 message variants (CampaignWriter → Gemini)
   c. Campaign saved in DB as DRAFT

3. USER launches Campaign
   └→ POST /api/campaigns/:id/launch
       ├→ SegmentEngine.compute() → list of matching customers
       ├→ Campaign status: RUNNING
       └→ campaignDispatchQueue.add(job)

4. DispatchWorker (BullMQ)
   ├→ Loads variants from DB
   ├→ Loads customer profiles
   ├→ For each customer: assigns variant → creates CampaignLog (QUEUED) → interpolates template
   └→ channelSendQueue.addBulk(perCustomerJobs)

5. ChannelWorker (BullMQ, 5 concurrent)
   ├→ [Real email]: Injects tracking pixel + click link → Nodemailer SMTP
   ├→ [Real WhatsApp]: Twilio API
   └→ [Demo simulation]: Realistic delivery/open/click/convert probabilities
       └→ On CONVERT: creates real Order + updates customer RFM in $transaction

6. After all logs processed:
   └→ checkCampaignCompletion() → Campaign status: COMPLETED
       └→ insightsGenerateQueue.add(job, delay: 2000ms)

7. InsightsWorker (BullMQ)
   └→ generateCampaignInsights()
       ├→ Computes per-variant + total metrics
       ├→ Gemini generates summary + insights + recommendations
       ├→ Saves AIInsight to DB
       ├→ Generates 384-dim embedding of campaign summary
       └→ Inserts into MarketingMemory (raw SQL for pgvector)

8. Future RAG queries
   └→ POST /api/ai/chat or /api/ai/build-segment
       └→ Embedding search → retrieves relevant memories → grounds Gemini response
```

---

## 10. COMPLETE DATA FLOW: AI Agent

```
USER enters goal: "Win back high-value customers who haven't bought in 60 days"
   └→ GET /api/ai/run-agent?goal=...

CampaignAgent.runCampaignAgent():

Step 1 ANALYZE: [SSE event]
   └→ DB queries: customer count, health distribution, top 5 cities, recent campaigns

Step 2 MEMORY: [SSE event]
   └→ getMemoryContext() → top 5 MarketingMemory by conversionRate

Step 3 PLAN: [SSE event]
   └→ Gemini call with full context → structured JSON:
       - analysis: insight, targetCohort, rationale
       - segment: name, description, filterRules
       - campaign: name, objective, channel, channelReason
       - explainability: recommendation, confidence, reasoning, alternatives

Step 4 SEGMENT: [SSE event]
   └→ SegmentEngine.preview(agentPlan.segment.filterRules) → count + sample

Step 5 MESSAGE: [SSE event]
   └→ generateCampaignVariants() → 4 personalized variants

Step 6 DRAFT: [SSE event]
   └→ Returns AIAgentResult (no DB writes yet)

USER reviews draft in AIAgent.tsx:
   └→ Sees: segment preview, all variants, explainability panel with confidence + reasoning

USER clicks "Approve & Launch":
   └→ POST /api/ai/approve-agent
       ├→ Creates Segment in DB (with computed count)
       ├→ Creates Campaign + all variants
       ├→ SegmentEngine.compute() → customer list
       └→ campaignDispatchQueue.add() → kicks off full dispatch pipeline
```

---

## 11. ENVIRONMENT VARIABLES

```env
# Database
DATABASE_URL=postgresql://user:pass@host:5432/xeno_crm  # Must have pgvector extension

# Redis
REDIS_URL=redis://localhost:6379          # Or rediss://... for Upstash TLS

# Auth
JWT_SECRET=your_super_secret_key
JWT_EXPIRES_IN=7d

# AI
GEMINI_API_KEY=your_google_ai_studio_key

# CORS + Tracking
FRONTEND_URL=http://localhost:5173        # Used in CORS + email tracking pixel URLs

# Email (SMTP)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password
SMTP_FROM="XENO CRM" <noreply@yourdomain.com>

# WhatsApp (Twilio)
TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxxxxx
TWILIO_AUTH_TOKEN=your_auth_token
TWILIO_WHATSAPP_NUMBER=whatsapp:+14155238886  # Twilio sandbox or approved number

# Server
PORT=3000
```

---

## 12. HOW TO RUN LOCALLY

### Backend
```bash
cd xeno-crm-backend
npm install
# Create .env with variables above
npx prisma db push        # Apply schema (requires PostgreSQL + pgvector)
npx tsx prisma/seed.ts    # Seed 1000 customers
npm run dev               # Starts tsx watch on port 3000
```

### Frontend
```bash
cd xeno-crm-frontend
npm install
# Create .env with: VITE_API_URL=http://localhost:3000 (or leave empty if using Vite proxy)
npm run dev               # Starts Vite dev server on port 5173
```

### With Docker
```bash
docker build -t xeno-crm-backend -f xeno-crm-backend/Dockerfile.dev .
docker run -p 3000:3000 --env-file .env xeno-crm-backend
# Automatically runs: schema push → seed → start server
```

---

## 13. DEMO CREDENTIALS

| Email | Password | Role |
|---|---|---|
| admin@xeno.com | admin123 | ADMIN |

---

## 14. KNOWN ISSUES / LIMITATIONS

1. **Model name**: `GeminiClient.ts` uses `'gemini-3.5-flash'` — verify this is a valid model string for your SDK version (may need `'gemini-1.5-flash'` or `'gemini-2.0-flash'`)
2. **Health score frequency**: Currently every 5 minutes (test mode) — should be nightly (`0 2 * * *`) for production
3. **Revenue in MarketingMemory**: Hardcoded as `converted * 1500` INR — not summed from actual order amounts
4. **`/auth/me` doesn't use `authMiddleware`**: Manually reads Authorization header — minor inconsistency
5. **Abandoned cart nudges**: The "Send Nudge" button in the UI only marks the row in local state — does not make an API call (marked as phase 2 feature in code comment)
6. **No tests**: No unit or integration tests found in either codebase
7. **No rate limiting**: API has no rate limiting middleware
8. **`as never` casts**: Used in several places as Prisma enum type escape hatches
9. **`AnalyticsSnapshot` not auto-populated**: The model exists and is read by the dashboard trend chart, but no worker is found that writes to it — this table may need manual population or a missing worker

---

## 15. RESUME BULLET POINTS

**Project headline:** *Xeno CRM — AI-Native Marketing Platform for Indian E-commerce*

---

**Resume bullets (pick the best for your role):**

1. **Architected and built a full-stack AI-powered CRM** using Hono (Node.js), Prisma ORM, PostgreSQL, React 18, and Vite — covering the complete marketing lifecycle from customer profiling to campaign delivery and analytics

2. **Engineered a type-safe Segment Engine** that translates recursive JSON filter rules (AND/OR/NOT logic) into Prisma WHERE clauses — supporting 13 customer attributes including RFM metrics, email engagement rates, and demographic filters — with real-time preview UI (count + sample customers)

3. **Built a distributed campaign delivery pipeline** using BullMQ (Redis) with 5 worker types, fan-out architecture (1 campaign job → N per-customer send jobs), idempotent processing via unique constraint guards, exponential backoff retries, and graceful campaign cancellation mid-flight

4. **Implemented real multi-channel message delivery** via Nodemailer SMTP (with 1×1 tracking pixel injection) and Twilio WhatsApp API, with automatic fallback to realistic stochastic simulation for demo accounts (92% delivery, 45% open, 25% click, 15% conversion probabilities)

5. **Integrated Google Gemini AI** for 4 distinct use cases: natural-language segment building, 4-variant campaign copywriting, post-campaign insight generation (with variant performance analysis), and a multi-step autonomous campaign agent — all using structured JSON schema-enforced output

6. **Built a RAG marketing intelligence system** using pgvector cosine similarity search over 384-dimensional embeddings generated locally via Xenova `all-MiniLM-L6-v2` — grounding Gemini chat responses in actual historical campaign performance data without external embedding API costs

7. **Implemented a multi-step SSE-streaming AI agent** that autonomously analyzes customer health distribution, retrieves memory-grounded historical context, generates segment filter rules, selects an optimal channel with justification, and writes personalized message variants — surfacing full explainability (confidence score, reasoning chain, alternatives considered) for human-in-the-loop approval

8. **Designed a Customer 360 health scoring system** using RFM (Recency + Frequency + Monetary) + email engagement (4×25 = 100pts), recomputed automatically via scheduled BullMQ jobs, used to power dynamic segmentation and campaign variant assignment

9. **Built email open/click tracking** using a 1×1 GIF pixel endpoint and click redirect endpoint — updating delivery events with idempotency to prevent duplicate recording, supporting real campaign funnel analytics (delivered → opened → clicked → converted)

10. **Implemented atomic order + customer RFM update** using Prisma `$transaction` — ensuring customer health scores, order counts, and lifetime spend are always consistent with actual purchase history, even during concurrent campaign conversion events

---

## 16. FILE COUNT SUMMARY

| Area | Files | Total Lines (approx) |
|---|---|---|
| Backend source (`src/`) | 25 files | ~3,800 lines |
| Prisma schema + seeds | 5 files | ~1,200 lines |
| Frontend source (`src/`) | 23 files | ~4,500 lines |
| Config files | 8 files | ~200 lines |
| **Total** | **~61 files** | **~9,700 lines** |
