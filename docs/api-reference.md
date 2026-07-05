# API Reference

Two surfaces: **first-party routes** under `/api/*` (used by the web app and Node GO) and the
**public developer + inference API** under `/api/v1/*` (scoped API keys). All routes are Next.js 16
route handlers in `src/app/api`.

## Authentication

- **Session cookie** (`nd_session`, `jose` HS256 JWT) for first-party browser routes.
- **API keys** (`nd_<mode>_<32 base32>`, Bearer) for programmatic + Node GO routes. Modes `test`/`live`,
  tiers `free`/`premium`, and scopes: `models:read/upload/write`, `datasets:read/upload`,
  `listings:write`, `payouts:read`, `deploy:write`, `webhooks:write`, `inference:run` (empty = full).
  Failures → `401` (bad key) / `402` (premium payment pending) / `403` (scope).

---

## First-party API (`/api/*`)

### Auth
| Method | Path | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Create account (email + password). |
| POST | `/api/auth/login` | Sign in, set session cookie. |
| POST | `/api/auth/logout` | Clear session. |
| GET | `/api/auth/session` | Current session. |

### Assets / marketplace
| Method | Path | Purpose |
|---|---|---|
| GET | `/api/assets` | Search/list assets. |
| POST | `/api/assets` | Publish an asset from a verified Storage path. |
| POST | `/api/assets/upload-url` | Mint a signed Supabase upload URL. |
| POST | `/api/assets/validate` | Validate an asset. |
| GET | `/api/assets/[slug]` | Listing detail. |
| GET | `/api/assets/[slug]/download` | Purchase/ownership-gated signed download URL (+ log). |
| GET | `/api/assets/[slug]/preview` | Free auto-generated preview. |
| * | `/api/assets/[slug]/reviews` \| `/save` \| `/trust` | Reviews, bookmarks, trust votes. |

### Stripe & payouts
| Method | Path | Purpose |
|---|---|---|
| POST | `/api/stripe/checkout` | Purchase Checkout Session (destination charge, 25/75 split). |
| * | `/api/stripe/connect/onboard` \| `/refresh` \| `/login` \| `/status` | Stripe Express onboarding + dashboard. |
| POST | `/api/stripe/webhook` | Signature-verified fulfillment (purchase, factory credits, usage settlement, premium key activation, `account.updated`, `charge.refunded`). |

### Dashboard
| Method | Path | Purpose |
|---|---|---|
| * | `/api/dashboard/api-keys` \| `/[id]` | Create / list / revoke keys. |
| POST | `/api/dashboard/billing/checkout` | Embedded checkout to settle metered usage. |
| * | `/api/dashboard/webhooks` \| `/[id]` \| `/deliveries` \| `/deliveries/[id]/retry` | Manage endpoints + inspect/retry deliveries. |

### AI Factory
| Method | Path | Purpose |
|---|---|---|
| POST/GET | `/api/factory/jobs` | Create a job (charges 5 credits) / list jobs. |
| * | `/api/factory/jobs/[id]` (+ `/approve`, `/clarify`, `/publish`, `/regenerate`, `/videos`, `/videos/sign`) | Job lifecycle. |
| * | `/api/factory/credits` \| `/credits/checkout` | Credit balance + purchase packs. |
| POST | `/api/factory/demo` | Public streamed landing demo (per-IP rate-limited). |

### Node GO capture
| Method | Path | Purpose |
|---|---|---|
| POST | `/api/capture/auth` | Email/password → device API key. |
| GET | `/api/capture/chores` | Chore catalog (+ geo bounties). |
| POST | `/api/capture/upload-url` | Signed video upload URL. |
| POST | `/api/capture/submit` | Submit metadata + path; server QC → Asset on accept. |
| GET | `/api/capture/stats` | Player stats. |

### Other first-party
`/api/discussions` (+ `[slug]`, `/replies`), `/api/follow` (+ `/status`), `/api/notifications`
(+ `/read`), `/api/earnings`, `/api/purchases`, `/api/stats`, `/api/creator-of-the-week`,
`/api/free-claims/me` (+ `/redeem`), `/api/enterprise/inquiries`, `/api/admin/assets/[id]`,
`/api/admin/users/[id]`, `/api/internal/factory/[...path]` (operator-gated proxy to the Python Factory).

---

## Public developer + inference API (`/api/v1/*`)

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/v1/chat/completions` | **OpenAI-compatible** chat completions (streaming + non-streaming), premium key required, per-token metering. |
| GET | `/api/v1/inference/models` \| `/api/v1/models` | List available models. |
| GET/POST | `/api/v1/models` | List / publish a listing programmatically. |
| GET | `/api/v1/models/[idOrSlug]` | Model/listing detail. |
| GET | `/api/v1/me` | Account + key info. |
| GET | `/api/v1/usage` | Metered usage. |
| GET | `/api/v1/payouts` | Sales summary + transactions (`payouts:read`). |
| * | `/api/v1/webhook_endpoints` (+ `/[id]`, `/[id]/events`) | Manage webhook endpoints. |

### Models (inference)
| Node model | Upstream (Groq) | Price (in / out per 1M tokens) |
|---|---|---|
| `node-reason-70b` | Llama 3.3 70B | $0.60 / $0.80 |
| `node-fast-8b` | Llama 3.1 8B | $0.05 / $0.08 |

### Webhook events
`listing.purchased`, `listing.published`, `listing.unpublished`, `asset.downloaded`,
`factory.job.completed`, `factory.job.published`, `payout.paid`. Deliveries are HMAC-SHA256 signed
(`nd-signature`) and retried 5× with exponential backoff.
