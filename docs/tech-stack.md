# Tech Stack

## Node Data — web (`forge-robotics`)

| Layer | Technology |
|---|---|
| Framework | **Next.js 16.2.6** (App Router), **React 19.2.4**, TypeScript 5 |
| ORM / DB | **Prisma 5.22** → **Supabase Postgres** (pooled `DATABASE_URL` + `DIRECT_URL`) |
| Object storage | **Supabase Storage** (`@supabase/ssr`, `@supabase/supabase-js`) |
| Payments | **Stripe 22** (server) + `@stripe/stripe-js` 9 (embedded checkout); **Stripe Connect Express** |
| Inference | **Groq** (`groq-sdk`) — AI Factory + re-branded premium API |
| Email | **Resend** |
| Auth / crypto | `jose` (JWT sessions), `bcryptjs` (password hashing) |
| Uploads | `tus-js-client` (resumable), `jszip` (Factory packaging) |
| Validation | `zod` |
| UI | **Tailwind CSS 4**, `framer-motion`, `lucide-react`, `clsx`, `tailwind-merge` |
| Hosting | **Vercel** |

**Scripts:** `dev`, `build` (`prisma generate && next build`), `stripe:listen`, `db:push`,
`db:studio`; `postinstall`/`predev` run `prisma generate` (+ `db push`).

**Notable env vars:** `DATABASE_URL`, `DIRECT_URL`, `SESSION_SECRET`, `NEXT_PUBLIC_APP_URL`,
`STRIPE_SECRET_KEY`, `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`, `STRIPE_WEBHOOK_SECRET`,
`NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`,
`GROQ_API_KEY`, `RESEND_API_KEY`, `EMAIL_FROM`, `SALES_NOTIFICATION_EMAIL`, `ADMIN_EMAILS`,
`INTERNAL_EMAILS`, `FACTORY_API_URL`, `NEXT_PUBLIC_NDGO_*`.

---

## Node GO — mobile (`node-go`)

| Layer | Technology |
|---|---|
| Runtime | **Expo SDK 56** (`~56.0.12`), **React Native 0.85.3**, React 19.2.3, TypeScript 6 |
| Routing | `expo-router` (file-based) |
| Camera / vision | `react-native-vision-camera` v5 (+ worklets), `react-native-fast-tflite`, Nitro modules (`react-native-nitro-modules`, `react-native-nitro-image`), `react-native-worklets(-core)`, `react-native-reanimated` 4 |
| Sensors / device | `expo-sensors` (IMU), `expo-location` (GPS), `expo-secure-store` (token), `expo-file-system` (upload), `expo-haptics`, `expo-asset`, `expo-constants`, `expo-linking` |
| UI | `react-native-svg` (bounding boxes), `lucide-react-native`, gesture-handler, safe-area-context, screens, async-storage |
| ML model | EfficientDet-Lite2 TFLite, 448×448 uint8, COCO-90 (`assets/models/detector.tflite`, ~7.6 MB) |

**Build config:**
- `app.json` — name "Node GO", bundle id `ai.node.go`, dark UI, camera/mic/location/motion
  permissions, `extra.apiBaseUrl = https://www.nodedata.ai`, EAS project id.
- `eas.json` — `simulator`, `preview` (Android **APK**), `production` (Android **app-bundle**,
  auto-increment).
- `babel.config.js` — `react-native-worklets/plugin` must be the **last** plugin.
- `metro.config.js` — registers `.tflite` as an asset extension.
- `.npmrc` — `legacy-peer-deps=true`.

**Distribution:** signed Android release APK live at `nodedata.ai/downloads/node-go.apk` (arm64,
~71 MB). iOS Xcode workspace compiles; not shipped (needs a paid Apple account).

**Runtime env:** `EXPO_PUBLIC_API_BASE_URL` overrides the marketplace base URL.
