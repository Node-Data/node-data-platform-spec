# Data Model

The web app uses **Prisma** against **Supabase Postgres** (`prisma/schema.prisma`). Datasource uses a
pooled `DATABASE_URL` plus a `DIRECT_URL` for migrations. Below is every entity and its role.

> Note: the source README describes an older local SQLite/disk setup; the current, deployed code
> targets Postgres + Supabase Storage.

## Core marketplace

### User
The account. Email, `passwordHash`, `name`, unique `slug`, avatar/bio/verified. Stripe Connect:
`stripeAccountId`, `stripeChargesEnabled`, `stripePayoutsEnabled`, `stripeDetailsSubmitted`,
`stripeAccountCountry`. AI Factory credits: `factoryFreeCredits` (default 125),
`factoryFreeCreditsResetAt`, `factoryPaidCredits`. Owns assets, purchases, reviews, API keys, usage,
webhooks, follows, threads, and notifications.

### Asset
The core listing. `slug`, `title`, `description`, `type`, `category`, `license`, `priceCents`
(0 = free), `version`, `status`. JSON arrays `frameworks` / `hardware` / `sensors` / `tags`;
compatibility flags `rosCompatible` / `jetsonCompatible` / `isaacSimCompatible` / `gpuRequired`; docs
+ benchmark. File fields (`storagePath`, `fileName`, `fileSize`, `fileExtension`); optional preview
video fields; free-sample preview fields (`previewKind`, `previewData`, `previewGeneratedAt`).
`validationStatus`, `downloadCount`, `featured`, `authorId`.

### Purchase
`assetId` + `buyerId` (unique together). `amountCents`, `platformFeeCents`, `creatorAmountCents`,
`currency`, `source`, `stripeSessionId` / `stripePaymentIntentId` (unique), `status`, `refundedAt`.
Encodes the 25/75 split at purchase time.

### Review · DownloadEvent · SavedAsset · TrustVote · Follow
- **Review** — rating + optional body, one per (asset, author).
- **DownloadEvent** — per-download log (asset, optional user).
- **SavedAsset** — bookmarks (unique user + asset).
- **TrustVote** — `trustworthy` boolean + note, one per (asset, voter).
- **Follow** — the follower/following graph.

## Community & engagement

### Thread · ThreadReply
Forum: category, pinned/locked, reply count, last-reply timestamp.

### Notification
Recipient `userId`, `type` (`review` / `save` / `follow` / `sale`), `actorId`, optional `assetId`,
JSON `metadata`, `read`.

### CreatorOfTheWeek · FreeClaim
Weekly leaderboard snapshot (score, asset/download counts, trust +/-, review count), unique per
`weekStart`; the winner gets a **FreeClaim** (claim a free asset, with `expiresAt`).

### EnterpriseInquiry
Sales contact form: name/email/company/teamSize/useCase/message, `status`.

## AI Factory

### FactoryJob
Owner, `prompt`, `assetType`, `status` (pipeline enum), JSON `analysis` / `buildPlan` /
`safetyReport` / `generatedMetadata` / `generatedDocs` / `generatedReadme` / `previewArtifacts`,
`difficulty`, `estimatedMinutes`, `estimatedCostCents`, `publishedAssetId`, timestamps.

### FactoryVideo · FactoryClarification · FactoryEvent · FactoryDemoUsage
- **FactoryVideo** — real source footage per job (storage path/name/size/mime/position).
- **FactoryClarification** — question / rationale / options / answer.
- **FactoryEvent** — event log (kind / stage / message / payload).
- **FactoryDemoUsage** — per-IP daily rate limit for the logged-out landing demo (`ip` PK, count,
  window end).

## API keys, inference billing & webhooks

### ApiKey
Owner, name, `mode` (test/live), `tier` (free/premium), unique `prefix`, SHA-256 `hash`, JSON
`scopes`, `pendingPayment`, `paidAt`, `lastUsedAt` / `expiresAt` / `revokedAt`.

### UsageRecord · UsagePayment
- **UsageRecord** — per premium inference call: model, prompt/completion/total tokens, `costMicros`
  (USD millionths), nullable `paymentId`.
- **UsagePayment** — settlement: `amountMicros` / `amountCents`, `status` (pending/paid), Stripe ids.

### WebhookEndpoint · WebhookEvent · WebhookDelivery
- **WebhookEndpoint** — url, JSON `events`, HMAC `secret`, `enabled`.
- **WebhookEvent** — type, JSON payload, `sourceId`, unique on (owner, type, sourceId) for
  idempotency.
- **WebhookDelivery** — status (pending/succeeded/failed/exhausted), attempts, last status/body/error,
  `nextAttemptAt`.

## Node GO capture

### CaptureSubmission
`choreId`, `status` (accepted/rejected), `qcScore`, `qcReport` (JSON), duration/width/height/fps,
`motionSamples`, `detectionFrames`, lat/long, `rewardCents`, creator, optional linked `assetId`. This
is where the authoritative server-side QC verdict for every Node GO submission is recorded.
