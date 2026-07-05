# Node Data — Platform Architecture & Specification

> **The marketplace for physical-AI training data — plus the mobile app that lets anyone produce it.**

Node Data is a two-sided marketplace for robotics and physical-AI assets (datasets, models, RL
environments, simulation packages, and real-world capture clips). Creators publish assets; buyers
license them; creators keep **75%** of every sale via Stripe Connect. Around that core sit four
adjacent systems: an **AI Factory** that generates publishable assets from a prompt, a **premium
OpenAI-compatible inference API**, a full **developer API** with scoped keys and webhooks, and
**Node GO** — a mobile app that turns object detection + AR into a game for producing robot-training
clips.

This repository is a **technical introduction to the whole platform**. It describes what has been
built across two production codebases so far, how the pieces fit together, and the concrete technical
specifications of each.

- **Node Data (web)** — Next.js 16 marketplace, developer platform, and AI Factory. Live at **nodedata.ai**.
- **Node GO (mobile)** — Expo / React Native app; on-device detection → AR chores → QC → marketplace. Android APK live at **nodedata.ai/downloads/node-go.apk**.

---

## Table of contents

| Document | What's in it |
|---|---|
| **[docs/overview.md](docs/overview.md)** | The product thesis, who it's for, the end-to-end flow, and current build status. |
| **[docs/architecture.md](docs/architecture.md)** | System diagram, how web + mobile + external services connect, money-math conventions, security model. |
| **[docs/website.md](docs/website.md)** | Node Data web app — every feature: marketplace, creator dashboards, Stripe Connect payouts, uploads, AI Factory, premium inference API, developer API, webhooks, community. |
| **[docs/node-go.md](docs/node-go.md)** | Node GO mobile app — vision pipeline, chore system, QC engine, telemetry capture, AR overlay, submission flow. |
| **[docs/data-model.md](docs/data-model.md)** | The full Prisma data model — every entity and relationship. |
| **[docs/api-reference.md](docs/api-reference.md)** | Every HTTP endpoint across both the web app and the developer/inference API. |
| **[docs/tech-stack.md](docs/tech-stack.md)** | Exact dependencies and versions for both codebases, plus build/deploy configuration. |
| **[docs/roadmap.md](docs/roadmap.md)** | What's done, what's in progress, and known gaps. |

---

## The one-paragraph pitch

Physical AI (robots that manipulate the real world) is bottlenecked on training data — real,
diverse, well-labeled clips of everyday manipulation tasks are scarce and expensive. Node Data
attacks this from both sides: a **marketplace** where anyone can buy or sell robotics/AI assets with
automatic 75/25 revenue splits, and **Node GO**, a phone app that gamifies producing that data —
point your camera at the world, the app detects objects on-device and floats AR "chore" signs over
them ("🍶 Pour from the bottle → +$3.25"), you record the clip, an automated QC engine scores it,
and passing clips become priced marketplace assets that pay you. On top of the marketplace sits a
generative **AI Factory** (turn a prompt into a publishable dataset), a metered **inference API**,
and a full **developer platform** with API keys, scopes, and webhooks.

---

## The end-to-end flow

```
                    ┌──────────────────────── NODE GO (mobile) ────────────────────────┐
                    │  camera → on-device TFLite detector → AR chore signs → record     │
                    │  clip + IMU + GPS → client QC → submit                            │
                    └───────────────────────────────┬──────────────────────────────────┘
                                                     │  API key (Bearer), signed upload
                                                     ▼
   ┌───────────────────────────────── NODE DATA (web / API) ─────────────────────────────────┐
   │                                                                                          │
   │   server QC ──▶ Asset created ──▶ Marketplace listing ──▶ buyer checkout (Stripe)        │
   │                                                              │                           │
   │   AI Factory (prompt → dataset) ──▶ Asset                    ▼                           │
   │                                              25% platform fee / 75% creator payout       │
   │   Premium inference API  ◀── metered per-token billing ──▶ (Stripe Connect destination)  │
   │                                                                                          │
   │   Developer API: scoped keys · webhooks · usage · payouts                                │
   └──────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Status at a glance

| Product | State |
|---|---|
| Node Data web marketplace | **Live** at nodedata.ai — Next.js 16 on Vercel, Supabase Postgres + Storage. |
| Stripe Connect 25/75 payouts | **Wired** — destination charges, Express onboarding, refunds. |
| AI Factory (generative asset builder) | **Built** — Groq-backed 5-stage pipeline, credit-metered. |
| Premium inference API | **Built** — OpenAI-compatible `/api/v1/chat/completions`, metered billing. |
| Developer API + webhooks | **Built** — scoped API keys, HMAC-signed webhook deliveries with retries. |
| Node GO Android | **Live** — signed release APK downloadable; on-device detection working. |
| Node GO iOS | **Built, not shipped** — full Xcode workspace; blocked on a paid Apple account. |

See **[docs/roadmap.md](docs/roadmap.md)** for detail.

---

## Repository / codebase map (source projects)

This spec describes two private application repositories:

- **`forge-robotics/`** — the Node Data web app (Next.js 16 App Router). Contains the marketplace,
  dashboards, AI Factory, inference API, developer API, and the server side of Node GO capture.
- **`node-go/`** — the Node GO mobile app (Expo SDK 56 / React Native 0.85).

> Naming note: the web project's internal directory is still called `forge-robotics` from before the
> **FORGE → Node Data** rebrand. The canonical brand is **Node Data**; the operating entity is
> **Node, Inc.** (Delaware C-Corp, in formation).
