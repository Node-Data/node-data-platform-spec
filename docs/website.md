# Node Data — Web App Specification

The web app (`forge-robotics`, Next.js 16 App Router) is the platform core: marketplace, creator
dashboards, payments, AI Factory, inference API, developer API, community, and the Node GO backend.

---

## 1. Marketplace

**Pages:** `/` (landing), `/marketplace` (grid), `/marketplace/[slug]` (detail), `/search`,
`/pricing`, `/developers/[slug]` (public creator profile).

- **Assets** are the core listing: title, description, type, category, license, price (0 = free),
  version, and rich metadata — frameworks, hardware, sensors, tags, plus compatibility flags
  (`rosCompatible`, `jetsonCompatible`, `isaacSimCompatible`, `gpuRequired`).
- **Files** live in Supabase Storage; the listing stores the storage path, filename, size, and
  extension. Optional **preview video** fields support a playable teaser.
- **Free auto-generated previews:** the server generates a bounded preview (`telemetry`, `tabular`,
  `pointcloud`, or `code`) from a range-read prefix of the *real* file, so buyers can inspect data
  before purchase without exposing the full asset.
- **Discovery:** full-text-ish search (`searchAssets`), category/framework/hardware filters,
  trending, featured, and a weekly **Creator of the Week** leaderboard.
- **Social proof per listing:** reviews (1 per buyer), **trust votes**, saves/bookmarks, download
  counts.

**Downloads** are gated by `userCanDownload` (ownership, purchase, or free) and served via a
short-lived signed Storage URL; each download increments the count and logs a `DownloadEvent`.

---

## 2. Accounts, auth & creator dashboards

**Auth pages:** `/sign-in`, `/setup` (onboarding). Sessions are JWTs (`jose`, HS256) in the
`nd_session` cookie; passwords are bcrypt-hashed.

**Creator dashboard** (`/dashboard`, gated by middleware):

| Surface | Purpose |
|---|---|
| `/dashboard` | Creator home — assets, earnings, activity. |
| `/dashboard/assets/[slug]/edit` | Edit a listing. |
| `/dashboard/payouts` | Stripe Connect onboarding + payout status. |
| `/dashboard/api-keys` | Create/revoke scoped API keys. |
| `/dashboard/billing` | Settle metered inference usage. |
| `/dashboard/webhooks` | Manage webhook endpoints + inspect deliveries. |
| `/purchases`, `/saved`, `/notifications` | Buyer library, bookmarks, in-app notifications. |
| `/upload` | Publish a new asset. |

---

## 3. Payments & Stripe Connect (25 / 75 split)

- **Platform fee:** 2500 bps = **25%**; creators keep **75%**.
- **Onboarding:** creators connect a **Stripe Express** account
  (`/api/stripe/connect/onboard|refresh|login|status`), with `account.updated` webhooks syncing
  `chargesEnabled` / `payoutsEnabled` / `detailsSubmitted` back onto the `User`.
- **Purchase:** `POST /api/stripe/checkout` creates a Checkout Session using **destination charges**
  (`application_fee_amount` + `transfer_data.destination`) so the creator's 75% is routed directly to
  their connected account. Self-purchase, duplicate purchase, and unconnected creators are blocked.
- **Fulfillment:** the signature-verified webhook upserts a `Purchase` (recording amount, platform
  fee, creator amount), emits `listing.purchased`, and notifies the seller.
- **Refunds:** `charge.refunded` marks the `Purchase` refunded.

Paid listings require the creator to have Stripe payouts enabled before the asset can be published.

---

## 4. File upload

- Browser/app upload **directly to Supabase Storage** via signed upload URLs (`tus-js-client`
  resumable client), bypassing Vercel's ~4.5 MB request-body limit.
- The server records the path only after verifying the object exists (`statObject`) and that it lives
  under the uploader's own prefix (`user/<id>/`).
- Free-tier upload cap: `MAX_UPLOAD_BYTES = 50 MB`.
- `jszip` is used server-side to package AI Factory datasets (artifacts + real source videos) into a
  single downloadable archive.

---

## 5. AI Factory (generative asset builder)

**Pages:** `/factory`, `/factory/new`, `/factory/[id]`, `/factory/billing`. **API:** `/api/factory/*`.
**Backend:** Groq LLM (`groq-sdk`), credit-metered.

A user describes a dataset/model (optionally uploading real source footage) and a **5-stage pipeline**
(`src/lib/factory/orchestrator.ts`) produces a publishable, documented, safety-reviewed asset. Each
stage is an LLM call that writes a `FactoryEvent` to a live event log:

1. **Analyze** — classify the request into one of six asset types; detect domain, modality, scale,
   audience. Uploaded footage → treated as a real-data build.
2. **Clarify** — ask 1–4 clarifying questions if needed (`awaiting_clarification`).
3. **Plan + estimate** — goal, outputs, steps, risks, success criteria, plus difficulty / time /
   cost estimates (`awaiting_approval`).
4. **Generate** — produce full file artifacts (code, JSON, YAML, Markdown, CSV, schemas); real-footage
   jobs get extraction/annotation pipelines instead of synthesis.
5. **Metadata + docs + safety** (in parallel) — marketplace metadata, README/docs, and a strict
   safety verdict (`pass` / `review` / `block`). Then `publishJob` zips artifacts + videos, uploads
   to Storage, creates the Asset (blocked if the safety verdict is `block`), and emits
   `factory.job.published` + `listing.published`.

**Credits:** 125 free credits/day (UTC refill), 5 credits per request, plus purchasable packs
($5 / $20 / $50). A public, logged-out **landing demo** (`/api/factory/demo`) runs a single streamed
analyze+plan call, rate-limited to 2 runs per IP per day.

> There is a **second, separate "factory"** — the internal **AI Package Factory** at
> `/internal/factory` (operator-gated via `isInternalUser`). It is a thin proxy that forwards to an
> external Python/FastAPI service (`FACTORY_API_URL`) which builds **Jetson vision packs** (person
> detector, MediaPipe face detection, hand tracking, YOLOv8 on Orin Nano). This is distinct from the
> Groq-based user AI Factory above.

---

## 6. Premium inference API (OpenAI-compatible, metered)

**Endpoint:** `POST /api/v1/chat/completions` (streaming SSE + non-streaming). Point any OpenAI SDK
at `/api/v1` with a **premium API key**.

- **Node-branded models** proxy to Groq upstreams (the upstream id is never exposed):
  - `node-reason-70b` → Llama 3.3 70B — $0.60 / $0.80 per 1M input / output tokens.
  - `node-fast-8b` → Llama 3.1 8B — $0.05 / $0.08 per 1M tokens.
- **Metering:** each call records a `UsageRecord` (prompt/completion/total tokens + `costMicros`).
- **Settlement:** developers settle accrued usage via an embedded Stripe checkout from
  `/dashboard/billing` (min $0.50), which claims unbilled records under a `UsagePayment` in a single
  transaction.
- **Activation:** live premium keys start `pendingPayment` and require a $20 one-time Stripe checkout
  to activate (auth returns `402` until then).

---

## 7. Developer API + webhooks

**Public API under `/api/v1/*`** (scoped API keys):

- `models` (list / publish a listing programmatically), `models/[idOrSlug]`, `inference/models`.
- `me` (account + key info), `usage` (metered usage), `payouts` (sales summary + transactions,
  `payouts:read` scope).
- `webhook_endpoints` + `[id]` + `[id]/events`.

**Webhooks** (`src/lib/webhooks/*`):

- Event types: `listing.purchased`, `listing.published`, `listing.unpublished`, `asset.downloaded`,
  `factory.job.completed`, `factory.job.published`, `payout.paid`.
- Events are recorded idempotently, then fanned out to subscribed endpoints.
- Each delivery is **HMAC-SHA256 signed** (`nd-signature`), retried up to 5 times with exponential
  backoff (10s → 1m → 5m → 30m → 2h), with a worker-less opportunistic drain.

---

## 8. Community & social

- **Forum:** `/community`, `/community/new`, `/community/t/[slug]` — threads + replies with
  categories, pinning, locking.
- **Graph:** follows (follower/following), reviews, trust votes, saves.
- **Creator of the Week:** weekly leaderboard snapshot; the winner gets a **free-claim** reward
  (claim a free asset before it expires).
- **Notifications:** in-app notifications for `review`, `save`, `follow`, and `sale` events.

---

## 9. Enterprise & admin

- **Enterprise:** `/enterprise` contact-sales form → creates an `EnterpriseInquiry` and sends both a
  sales notification and an acknowledgement email via Resend.
- **Admin** (email-allowlist gated): `/admin`, `/admin/assets`, `/admin/users` for moderation and
  management.

---

## 10. Documentation site

A full in-app docs site under `/docs/*` (~18 pages): getting-started, authentication, api-keys,
api-reference, ai-factory, creating-listings, publishing-datasets, uploading-models,
deploying-models, model-versioning, pricing-revenue, licensing, safety-moderation, sdks, changelog.

---

## 11. Node GO landing / distribution

`/nd-go` hosts the Node GO landing page and download links (Android APK, iOS/TestFlight when
available), driven by `NEXT_PUBLIC_NDGO_*` environment variables. The APK itself is served from
Storage at `nodedata.ai/downloads/node-go.apk`.
