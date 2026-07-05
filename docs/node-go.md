# Node GO — Mobile App Specification

**"Pokémon GO for robot-training data."** Point the phone at the real world → an on-device model
detects objects → AR "digital signs" float over them offering robot-training **chores** → record a
clip with IMU + GPS → an on-device QC engine scores it → submit to the Node Data marketplace, where
passing clips become priced training assets paying the contributor **75%** of every sale.

Codebase: `node-go` — Expo SDK 56 / React Native 0.85. Uses native modules (camera, TFLite, Nitro),
so it requires a real dev/production build — **Expo Go will not work**.

```
 camera frame ─▶ TFLite detector (on-device) ─▶ detections
                                                    │
                              chore matcher ◀───────┘  (object → chore, ranked)
                                 │
                                 ▼
            AR overlay: bounding boxes + chore "signs" (+$reward)
                                 │  tap record
                                 ▼
   record video + IMU + GPS ─▶ client QC ─▶ review screen
                                 │  submit
                                 ▼
   signed upload → POST /api/capture/submit ─▶ server QC ─▶ Asset created + payout
```

---

## 1. App structure (expo-router)

```
app/
├── _layout.tsx          Root stack (GestureHandler + SafeArea + dark status bar)
├── (tabs)/
│   ├── _layout.tsx      Bottom tab navigator (3 tabs)
│   ├── index.tsx        "Capture" — camera / AR main screen
│   ├── chores.tsx       "Chores" — catalog list
│   └── profile.tsx      "Profile" — stats / earnings / auth
├── review.tsx           QC review + submit (modal)
└── sign-in.tsx          Marketplace sign-in (modal)
```

- **Capture screen** — the heart of the app. Renders a `<Camera>` with two outputs: the TFLite frame
  processor and a 1080p30 video recorder. Detections drive the AR overlay; the shutter shows
  `Tap to record · +$X.XX` for the top-ranked chore. A 1500 ms "sticky" grace window keeps the
  suggestion visible when an object briefly leaves frame (prevents flicker). Haptics on record
  start/stop. On finish it builds the capture, runs QC, and routes to the review modal.
- **Chores screen** — a list of all chores (from the server, with a bundled fallback) showing reward,
  instruction, difficulty/action/duration, and trigger labels.
- **Profile screen** — signed-in user card, pending/paid earnings ("keeps 75% of each sale"), and a
  stat grid (captures, accepted, accept rate, day streak, distinct objects). Degrades gracefully to
  local totals when offline.
- **Review screen** — quality-score card vs the acceptance threshold, per-check pass/fail rows,
  metadata, and the submit flow (requires sign-in; shows the payout result).
- **Sign-in screen** — marketplace email/password → device API key.

---

## 2. Vision / detection pipeline

Files: `lib/vision/{detectionEngine.ts, useObjectDetector.ts, labels.ts}`.

- **Model:** EfficientDet-Lite2, post-processed TFLite (Task Library / metadata build), int8,
  **448×448 uint8** input, **COCO-90** label space. Bundled at `assets/models/detector.tflite`
  (~7.6 MB). Emits the four standard SSD-postprocess tensors (boxes, classes, scores, count).
- **Model loading:** the model is resolved through `expo-asset` to a real `file://` URI before
  `loadTensorflowModel(...)`. This is required because fast-tflite's Android loader reads bytes from
  a URL; a bare `require()` resolves to a scheme-less resource name in release builds and throws
  "no protocol" (the detector would silently never load). CPU delegate.
- **Frame acquisition:** a Vision Camera v5 `useFrameOutput` worklet at `rgb` / 640×480 with
  `enablePhysicalBufferRotation` (without rotation, Android delivers sideways buffers and the detector
  wildly misclassifies).
- **In-worklet processing:** reads the pixel buffer as a `Uint8Array`, handles **RGBA** by deriving
  bytes-per-pixel from `bytesPerRow / width` (skips the alpha channel; swaps channel order only for
  BGRA), does an **aspect-preserving center crop** and nearest-neighbor downscale into the 448×448×3
  buffer (stretching a 4:3 frame to square distorts objects and hurts accuracy), runs the model
  synchronously, decodes, and crosses only the decoded results back to JS.
- **Decode + labels:** boxes are `[ymin,xmin,ymax,xmax]` normalized → `{x,y,width,height}` clamped to
  `[0,1]`, filtered by score threshold (0.5). Labels use the **90-slot** original COCO indexing with
  gaps preserved so class ids line up.

The old `vision-camera-resize-plugin` (VisionCamera v4) was replaced by the hand-rolled worklet crop
because it won't compile on v5.

---

## 3. Chore system

Files: `lib/chores/{catalog.ts, matcher.ts}`.

A **chore** = `{ id, title, instruction, action, difficulty, triggerLabels[], rewardUsd,
minDurationSec, targetDurationSec, tags[] }`. Actions: `pick-place`, `open-close`, `pour`, `wipe`,
`fold`, `push-pull`, `press`, `rotate`, `stack`, `observe`. The client ships a canonical catalog; the
server serves the same shape and may add geo-targeted bounties.

**14 chores**, rewards **$1.50–$4.50** scaling with difficulty and data scarcity:

| Chore | Action | Difficulty | Triggers on | Reward | Min/Target s |
|---|---|---|---|---|---|
| Relocate the cup | pick-place | easy | cup, wine glass | $1.50 | 8 / 15 |
| Pour from the bottle | pour | medium | bottle, wine glass | $3.25 | 10 / 18 |
| Stack the bowls | stack | medium | bowl | $2.75 | 10 / 16 |
| Open & close the fridge | open-close | medium | refrigerator | $3.50 | 10 / 18 |
| Operate the microwave | press | hard | microwave | $4.50 | 12 / 22 |
| Open & close the oven | open-close | medium | oven | $3.75 | 10 / 18 |
| Wipe the sink | wipe | easy | sink | $2.00 | 12 / 20 |
| Wipe the table | wipe | easy | dining table | $2.00 | 12 / 20 |
| Sort the utensils | pick-place | medium | fork, knife, spoon | $3.00 | 12 / 20 |
| Shelve the book | pick-place | easy | book | $1.75 | 8 / 16 |
| Press remote buttons | press | medium | remote, cell phone, keyboard | $2.50 | 8 / 14 |
| Push & pull the chair | push-pull | easy | chair | $1.75 | 8 / 14 |
| Rotate & inspect the vase | rotate | medium | vase, potted plant | $2.50 | 10 / 16 |

Design notes: no "fold fabric" chore (COCO has no towel/laundry class); objects with no mapped chore
correctly produce **no** suggestion (no catch-all).

**Matcher** (`matcher.ts`): indexes chores by label, scores each (chore, detection) pair, dedupes to
the best detection per chore, and returns the top few. **Relevance = 0.55·confidence + 0.25·prominence
+ 0.20·centeredness** — reward is deliberately excluded so players aren't biased toward high-paying
chores; ranking reflects what's actually capturable right now.

---

## 4. QC engine

File: `lib/qc/engine.ts`. Deterministic and side-effect-free; runs client-side for instant feedback
**and** is re-run authoritatively on the server (client verdicts are never trusted alone).

**Acceptance:** weighted overall score ≥ **0.70** *and* no blocking check failed.

| Check | Weight | Blocking | Scores |
|---|---|---|---|
| Clip length | 0.20 | yes | duration vs chore min→target (ramps 0.7→1.0) |
| Resolution | 0.15 | yes | short side ≥ 720p (score = shortSide / 1080) |
| Object in frame | 0.30 | yes | fraction of frames where the target object is confidently visible (≥0.7 coverage; 0.5 for `observe`) |
| Motion | 0.20 | no | mean dynamic acceleration (gravity removed); manipulation expects real movement, `observe` expects a deliberate slow scan |
| Framing stability | 0.15 | no | low variance in per-frame detection count = steady framing |

The report returns the overall score, accept flag, per-check results, and human-readable reasons for
any failure.

---

## 5. Capture & telemetry

File: `lib/capture/recorder.ts`. A `CaptureRecorder`:

- On **start**, subscribes to the accelerometer + gyroscope at **20 Hz** (converting accel from
  g-units to m/s²) and takes a **best-effort one-shot GPS fix** (only if foreground permission is
  already granted; failure is non-fatal — geo is optional metadata).
- Every processed camera frame pushes a downsampled **detection trace** point (best target
  confidence + object count).
- On **finalize**, it assembles an immutable `RawCapture` bundling the video URI, resolution/fps,
  the motion samples, the detection trace, the optional location, and the start time.

A tiny external store (`lib/state/captureStore.ts`, `useSyncExternalStore`) hands the finished
capture from the camera screen to the review screen without serializing large motion/trace arrays
through router params.

---

## 6. API integration

Files: `lib/api/{config.ts, auth.ts, client.ts}`.

- **Base URL:** `EXPO_PUBLIC_API_BASE_URL` → `app.json extra.apiBaseUrl` (`https://www.nodedata.ai`)
  → `http://localhost:3000`.
- **Auth:** email/password → `POST /api/capture/auth` returns a marketplace **Bearer API key**
  (scopes `datasets:upload`, `payouts:read`); stored in **expo-secure-store**. The plaintext key
  never leaves the device except as the `Authorization` header.
- **Submit (3-step, direct-to-storage** — dodges Vercel's ~4.5 MB body cap):
  1. `POST /api/capture/upload-url` with the file size → signed Supabase URL + path.
  2. Binary `PUT` the mp4 to the signed URL.
  3. `POST /api/capture/submit` with `{ metadata, clientQc, videoPath }` where `metadata` is the
     `RawCapture` minus the video URI. Returns `{ accepted, assetId?, qc, rewardUsd, message }`.
- **Graceful degradation:** chores fall back to the bundled catalog and stats to local totals when
  the marketplace is unreachable, so the camera always works offline.

Server side (in `forge-robotics`): re-runs QC, creates the Asset on accept, and records the verdict
in a `CaptureSubmission` row.

---

## 7. AR overlay & UI

Files: `components/{DetectionOverlay.tsx, ui.tsx}`, `lib/theme.ts`.

- **DetectionOverlay** renders **only actionable objects** (those with a chore) — drawing every box
  per frame was the main source of lag. All bounding boxes are drawn in a **single SVG pass**; each
  anchor gets an object tag (`label score%`) and a chore "digital sign" (title + `+$reward`,
  highlighted when it's the active recording chore). A content-aware `React.memo` signature stops
  re-rendering a steady scene, and HUD updates are throttled to ~15fps while QC sampling runs every
  frame.
- **Theme:** a light, minimal visual system matching the Node Data website — off-white page, white
  surfaces, near-black ink, a single yellow primary action (with a gold accent for legible text),
  and difficulty colors (green/gold/red).

---

## 8. Native build & distribution

- **Bundle id:** `ai.node.go` (both platforms). App config in `app.json`; EAS build profiles in
  `eas.json` (`simulator`, `preview` → Android **APK**, `production` → Android **app-bundle** with
  auto-increment).
- **Android:** a signed release **APK is already built and live** at
  `nodedata.ai/downloads/node-go.apk` (arm64, ~71 MB), produced via the EAS `preview` profile.
- **iOS:** a full CocoaPods Xcode workspace (`NodeGO.xcworkspace`) **compiles**, but the app is not
  shipped — blocked on a paid Apple Developer account.
- **Permissions:** Camera, Microphone, Location (when-in-use), and Motion, with usage strings on iOS
  and the corresponding Android permissions.
- **Build gotchas encoded in the project:** `react-native-worklets/plugin` must be the last Babel
  plugin; Metro registers `.tflite` as an asset extension so the model bundles; `.npmrc` sets
  `legacy-peer-deps=true`.
