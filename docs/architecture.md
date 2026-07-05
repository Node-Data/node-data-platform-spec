# System Architecture

## High-level topology

```
┌─────────────────────────────┐         ┌──────────────────────────────────────────────┐
│        Node GO (mobile)     │         │              Node Data (web)                   │
│  Expo SDK 56 / RN 0.85      │         │  Next.js 16 App Router · React 19 · Vercel     │
│                             │         │                                                │
│  • Vision Camera v5 +       │  HTTPS  │  App Router pages (marketplace, dashboards,    │
│    fast-tflite detector     │────────▶│    factory, docs, admin)                       │
│  • Chore matcher            │  Bearer │  Route handlers (/api/*, /api/v1/*)            │
│  • Client QC engine         │  APIkey │  Server QC · Stripe · Groq · webhooks          │
│  • IMU + GPS capture        │         │                                                │
│  • Direct-to-storage upload │────────▶│  Prisma ORM                                    │
└─────────────────────────────┘  signed └───────┬───────────────┬───────────────┬────────┘
                                  PUT            │               │               │
                                                 ▼               ▼               ▼
                                        ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
                                        │  Supabase    │ │   Stripe     │ │    Groq      │
                                        │  Postgres +  │ │  Connect +   │ │  (LLM        │
                                        │  Storage     │ │  Checkout    │ │  inference)  │
                                        └──────────────┘ └──────────────┘ └──────────────┘
                                                                 │
                                        ┌──────────────┐         │  Resend (email)
                                        │  Internal    │         │  ┌──────────────┐
                                        │  Python      │◀────────┘  │   Resend     │
                                        │  Factory API │  proxy     └──────────────┘
                                        │  (Jetson     │
                                        │  packs)      │
                                        └──────────────┘
```

## Components

### Node Data web (Next.js 16 App Router)

The web app is the platform's core and the backend for everything, including Node GO. It is a single
Next.js project deployed on Vercel with:

- **App Router pages** for all user-facing surfaces (marketplace, listing detail, creator dashboard,
  AI Factory, docs, admin, community).
- **Route handlers** under `/api/*` for first-party actions and `/api/v1/*` for the public developer
  and inference API.
- **Server-side libraries** (`src/lib/*`) that hold all domain logic: auth/sessions, Stripe Connect,
  the QC engine, inference metering, the AI Factory orchestrator, webhook dispatch, and storage.
- **Prisma** as the single ORM against Supabase Postgres.
- **Middleware** (`src/middleware.ts`) that gates `/upload`, `/dashboard`, `/settings`, and `/admin`
  behind a JWT session cookie.

### Node GO mobile (Expo / React Native)

A native app (native modules → no Expo Go; requires a dev/production build) that runs an on-device
TFLite detector in a Vision Camera frame-processor worklet, matches detections to chores, records
clips with telemetry, runs client-side QC, and submits to the web API. It is a **pure client** of the
Node Data API — it holds no database and talks to the platform over HTTPS with a Bearer API key.

### External services

| Service | Role |
|---|---|
| **Supabase Postgres** | Primary database (via Prisma; pooled `DATABASE_URL` + direct `DIRECT_URL`). |
| **Supabase Storage** | Object storage for asset files and capture videos; browser/app upload directly via signed URLs (bypasses Vercel's ~4.5 MB body cap). |
| **Stripe** | Checkout for purchases and credit/settlement payments; **Stripe Connect (Express)** for creator payouts. |
| **Groq** | LLM inference backend for both the AI Factory and the re-branded premium inference API. |
| **Resend** | Transactional email (enterprise sales notifications + acknowledgements). |
| **Internal Python Factory** | A separate FastAPI service (default `http://localhost:8000`) that builds Jetson vision packs; reached only through an internal, operator-gated proxy route. |

## Key request flows

### Buying an asset (Stripe Connect destination charge)

1. Buyer clicks purchase → `POST /api/stripe/checkout` creates a Stripe Checkout Session with
   `payment_intent_data.application_fee_amount` (the 25% platform fee) and
   `transfer_data.destination` (the creator's connected account).
2. Stripe collects payment; **75% is routed directly to the creator's Express account**.
3. `POST /api/stripe/webhook` (signature-verified) fulfills: it upserts a `Purchase` row recording
   the exact split, emits a `listing.purchased` webhook, and creates an in-app "sale" notification.
4. Refunds arrive as `charge.refunded` and mark the `Purchase` refunded.

### Node GO capture → marketplace asset

1. Mobile app records a clip and runs **client QC** for instant feedback.
2. App requests a signed upload URL (`/api/capture/upload-url`), `PUT`s the video straight to
   Supabase Storage, then `POST /api/capture/submit` with metadata + the storage path.
3. The server **re-runs QC authoritatively** (`src/lib/capture.ts`). Client verdicts are never
   trusted alone.
4. On accept, a marketplace **Asset** is created (priced at `reward / 0.75` so the contributor's
   reward equals their 75% share), and a `CaptureSubmission` row logs the verdict.

### Premium inference call (metered)

1. Developer points any OpenAI SDK at `/api/v1` with a **premium API key**.
2. `POST /api/v1/chat/completions` authenticates the key, maps the Node model id to a Groq upstream
   model, streams/returns a re-branded response, and records token usage.
3. Usage accrues in **USD micros**; the developer settles the balance via an embedded Stripe checkout
   from `/dashboard/billing` (minimum settle $0.50).

## Money-math conventions

To avoid floating-point drift, money is represented as integers throughout:

- **Marketplace & Stripe amounts:** integer **cents**.
- **Platform fee:** `PLATFORM_FEE_BPS = 2500` basis points = **25%** (creator keeps 75%). Fee is
  computed with a floor.
- **Inference metering:** **USD micros** (`1_000_000` micros = $1) for per-token costs, converted to
  cents (`MICROS_PER_CENT = 10_000`) only at settlement. Minimum settlement is 50 cents.
- **AI Factory:** a credit system — `DAILY_FREE_CREDITS = 125`, `COST_PER_REQUEST = 5` credits per
  job, plus purchasable credit packs ($5 / $20 / $50).
- **Premium key activation:** `PREMIUM_KEY_PRICE_CENTS = 2000` ($20 one-time) to activate a live
  premium key.

## Security & auth model

- **Interactive sessions:** email + password (bcrypt, 12 rounds) → a `jose` HS256 JWT in an
  `nd_session` cookie (30-day expiry), enforced by middleware on protected routes.
- **Programmatic access:** API keys formatted `nd_<mode>_<32 base32>` with a 12-char public prefix
  and a SHA-256 hash stored (plaintext shown once). Keys carry a **mode** (test/live), a **tier**
  (free/premium), and a **scope** set.
- **Scopes:** `models:read/upload/write`, `datasets:read/upload`, `listings:write`, `payouts:read`,
  `deploy:write`, `webhooks:write`, `inference:run` (empty scope set = full access). Auth failures
  return `401` (bad key), `402` (payment pending on an unactivated premium key), or `403` (missing
  scope).
- **Admin:** email-allowlist gate (`ADMIN_EMAILS`). **Internal tools:** separate allowlist
  (`INTERNAL_EMAILS`) via `isInternalUser`.
- **Webhooks:** every delivery is HMAC-SHA256 signed (`nd-signature` header) with a per-endpoint
  secret; events are idempotent and delivered with exponential-backoff retries.
- **Storage:** all uploads/downloads use short-lived signed URLs; the service-role key never leaves
  the server.
