# Overview

## The problem

Modern robotics increasingly runs on learned policies (imitation learning, RL, VLA models) rather
than hand-coded control. Those policies are only as good as their training data, and for **physical
manipulation** — picking, pouring, opening, wiping, stacking — that data is:

- **Scarce** — there is no ImageNet-scale corpus of everyday manipulation clips.
- **Expensive** — collecting it usually means teleoperation rigs, lab time, or paid annotators.
- **Homogeneous** — most public datasets come from a handful of labs and environments.

Meanwhile, robotics teams that *do* produce good data have no clean way to monetize it, and teams
that need it have no marketplace to buy it.

## The solution — two products, one loop

**Node Data** is the marketplace and developer platform. **Node GO** is the supply engine that lets
anyone with a phone produce marketplace-grade data. Together they form a closed loop:

1. A contributor opens **Node GO**, points the phone at their kitchen or workshop.
2. An on-device model detects objects and the app surfaces **chores** — concrete manipulation tasks
   tied to what it sees ("Pour from the bottle → +$3.25").
3. They record the task; the phone captures video + motion (IMU) + a GPS fix.
4. An automated **QC engine** scores the clip; the app re-runs QC on the server for authority.
5. Passing clips become **priced assets** on the Node Data marketplace.
6. Buyers (robotics teams, researchers) license assets; the contributor keeps **75%**.

On top of that supply/demand loop, Node Data adds three developer-facing systems:

- **AI Factory** — describe a dataset or model in plain language and a generative pipeline produces
  a publishable, documented, safety-reviewed asset.
- **Premium inference API** — an OpenAI-compatible chat-completions endpoint with metered billing.
- **Developer API + webhooks** — programmatic publishing, purchasing, usage, and payouts with
  scoped API keys and signed webhook deliveries.

## Who it's for

| Audience | What they do on the platform |
|---|---|
| **Data contributors** | Use Node GO to earn by recording manipulation clips. |
| **Creators / vendors** | Publish datasets, models, RL environments, and workflows; earn 75% per sale. |
| **Robotics teams & researchers** | Buy training assets; consume the inference API; integrate via the developer API. |
| **Enterprises** | Contact sales for volume/licensing (built-in enterprise inquiry flow). |
| **Node operators (internal)** | Use the internal AI Package Factory to build Jetson-ready vision packs. |

## Asset types

The marketplace and AI Factory are organized around these categories:

- **Datasets** — robotics manipulation clips, sensor logs, labeled corpora.
- **Models** — trained networks, policies, vision systems.
- **RL environments** — simulation/training environments.
- **AI workflows** — reproducible pipelines.
- **Training pipelines** — end-to-end training recipes.
- **Labeling projects** — annotation task definitions.
- **Node GO captures** — real-world clips produced by the mobile app.

## Current build status

Both codebases are past prototype and running in production configurations:

- The **web app is deployed** (Vercel + Supabase) and serving a live marketplace with a seeded
  creator account and real downloadable assets.
- **Stripe Connect** is fully wired for split payouts, including onboarding and refund handling.
- The **AI Factory, premium inference API, developer API, and webhook system** are all implemented
  end-to-end.
- The **Node GO Android build is live** as a downloadable, signed APK with working on-device
  detection. The **iOS build compiles** but is not shipped (blocked on a paid Apple Developer
  account).

For the detailed state and known gaps, see **[roadmap.md](roadmap.md)**.
