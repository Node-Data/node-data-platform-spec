# Status & Roadmap

## Done — shipped or fully implemented

- **Web marketplace** — Next.js 16 on Vercel, Supabase Postgres + Storage. Browse, search, listing
  detail, free auto-generated previews, purchase, gated downloads, reviews, trust votes, saves.
- **Auth & sessions** — email/password with bcrypt + `jose` JWT cookies; middleware-gated routes.
- **Stripe Connect 25/75 payouts** — Express onboarding, destination-charge checkout, webhook
  fulfillment, refund handling.
- **Developer API** — scoped API keys (test/live, free/premium), programmatic publishing,
  `/api/v1/me`, `/usage`, `/payouts`.
- **Premium inference API** — OpenAI-compatible `/api/v1/chat/completions`, Groq-backed, per-token
  metering in USD micros, embedded-checkout settlement, $20 activation.
- **AI Factory** — Groq 5-stage generative pipeline (analyze → clarify → plan → generate → metadata
  + docs + safety), credit metering (125 free/day + packs), auto-publish to the marketplace, public
  landing demo.
- **Webhooks** — subscribable endpoints, HMAC-signed deliveries, idempotency, 5× exponential-backoff
  retries.
- **Community** — forum threads/replies, follows, notifications, Creator of the Week + free claims.
- **Enterprise** — contact-sales inquiry flow with Resend emails.
- **Internal AI Package Factory** — operator-gated proxy to a Python/FastAPI service that builds
  Jetson vision packs.
- **Node GO (Android)** — signed release APK live and downloadable; on-device EfficientDet-Lite2
  detection working, chore matching, AR overlay, client + server QC, telemetry capture, direct
  submission to the marketplace.
- **Live data** — a seeded creator account and real downloadable assets exist on production.

## In progress / near-term

- **Node GO iOS** — the Xcode workspace compiles; shipping is blocked on a **paid Apple Developer
  account** (TestFlight / App Store distribution).
- **Corporate** — Node, Inc. (Delaware C-Corp) in formation.

## Known gaps & notes for a new collaborator

- The web project directory is still named **`forge-robotics`** (pre-rebrand); the brand is **Node
  Data**.
- The web **README is stale** — it describes a local SQLite/disk setup; the deployed code uses
  Postgres (Supabase) + Supabase Storage + Vercel. Trust the code, not that README.
- Two distinct "factory" systems exist and shouldn't be conflated: the **user AI Factory** (Groq,
  credit-metered, `/factory`) and the **internal AI Package Factory** (Python proxy,
  `/internal/factory`).
- A couple of in-code doc comments in Node GO still reference the older EfficientDet-**Lite0 320×320**
  model; the actual bundled model and config are **Lite2 448×448**.
- Node GO's declared capture resolution (1080p30) is a constant fed into QC rather than measured back
  from the recorded file.
