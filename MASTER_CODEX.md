---
title: "[[Wavelord Math Lab]]"
aliases:
  - Wavelord Math Lab
  - Wavelord-Math-Lab
  - Wave Buddy
tags:
  - obsidian-codex
  - wavelord-math-lab
  - wave-buddy
  - threejs
  - android-overlay
  - ai-tutor
  - voice-transcription
updated: 2026-11-26
---

# [[Wavelord Math Lab]]

## 1. WHAT IS IT?
- **What it does:** Wavelord Math Lab is an interactive 3D and 2D math and visual simulation lab with 26 math topics, 9 mathematical art/physics studio simulations, a formula solver, a floating scientific calculator, and a draggable AI companion called **Wave Buddy**. It collapses down into a floating Wave Buddy calculator orb on web and Android overlays so users can drag it around, transcribe voice notes to text, chat with AI, use the calculator, or jump back into the main lab.
- **Problem it solves:** Makes abstract math topics (volume, trigonometry, negatives, primes, chaos attractors, standing waves) visually concrete while letting learners keep a floating calculator and voice-capable AI tutor accessible on top of other screens without losing their place.
- **Who is it for:** Students, self-learners, teachers, and everyday users needing quick visual math intuition, step-by-step formulas, or a floating AI math/voice helper.
- **Why did I build it:** NOT IN FILES (inferred purpose from code comments & UI: to combine plain-English visual math explanations, interactive 3D/2D labs, Times Tables speed drills, and an always-reachable Android/web floating overlay companion).

---

## 2. FEATURES - ALL OF THEM
- **Feature:** 3D Math Sandbox (`Three.js` r128) - **What it does:** Renders interactive 3D marbles (addition/subtraction), stacked blocks (multiplication), extruded pizza slices (division/fractions), and translucent comparison solids (cylinder, 1/3 cone-in-cylinder, sphere, unit-cube cuboid, 1/3 pyramid-in-box). - **How it works:** Builds `THREE.Mesh` geometries in `solid` group with `Orbit`-style pointer drag (`lastPtrX`/`lastPtrY`), wheel zoom, auto-spin toggle, and animated marble/block interpolation in `animate()`. - **Status:** Working
- **Feature:** 2D Interactive Math & Visual Studio Canvas (`#c2`) - **What it works on:** Renders 18 math topics (`pyt`, `neg`, `unit`, `eul`, `sin`, `primes`, `tables`, `circle`, `fractions`, `perimeter`, `percent`, `angles`, `factors`, `surface`, `speed`, `money`, `stats`) and 9 Visual Studio labs (`eulerViz`, `fibFlower`, `sunflower`, `sinphoney`, `galaxy`, `roseMorph`, `lorenz`, `voronoi`, `cymatics`). - **How it works:** `draw2()`, `drawNew2()`, `drawStudio2()`, `drawNeg2()`, `drawUnitCircle()`, `drawLorenz()`, `drawVoronoi()`, and `drawCymatics()` scale canvas by `devicePixelRatio` (`dpr`) and redraw per frame from slider state `p`. - **Status:** Working
- **Feature:** Plain-English 5-Card Topic Breakdown (`#info`) - **What it does:** Explains every topic across `What is it doing?`, `Why does it work?`, `Who uses this in real life?`, `Words in plain English`, and `Try this`. - **How it works:** `fillInfo(t)` populates `#explain`, `#why`, `#real`, `#jargon`, and `#try` from each topic entry in `T` / `STUDIO`. - **Status:** Working
- **Feature:** Quick Check Quiz (`#chal`) - **What it does:** Generates a topic-specific numeric question with streak tracking. - **How it works:** `newQ()` calls `t.q()` and `checkQ()` checks `Math.abs(v - ch[1]) < 0.2`, updating `#st` streak. - **Status:** Working
- **Feature:** Times Tables Rush (`#rush`) - **What it does:** 60-second timed multiplication game with 4 multiple-choice buttons, streak fire bonuses, 3 difficulty levels, and persisted high score. - **How it works:** `startRush()`, `nextRushQ()`, and `updateRush()` run a `1000ms` interval timer and persist `wavelord_best` in `localStorage`. - **Status:** Working
- **Feature:** Formula Lab & Quick Expression Evaluator (`#fv`) - **What it does:** Interactive calculator for 12 preset formulas (circles, cylinders, cones, spheres, rectangles, cuboids, Pythagoras, tip, sale price, speed) showing step-by-step substitution, plus a live expression input (`#ci`). - **How it works:** `buildF()`, `fInputs()`, `fCalc()`, and `evalMathExpr()`. - **Status:** Working
- **Feature:** Topic Search & Pinned Favorites (`#search`, `#nav`) - **What it does:** Real-time sidebar topic filtering plus `★`/`☆` pinning to a `Pinned Favorites` group at the top of the sidebar. - **How it works:** `buildNav(filter)` and `toggleFav(id, ev)` persisted to `localStorage` (`wavelord_favs`). - **Status:** Working
- **Feature:** Draggable Wave Buddy Orb (`#buddyBub`) - **What it does:** Single unified floating calculator icon orb (styled with `[[/icon-192.png]]`) that can be dragged anywhere in the viewport and tapped to open `#buddyHub`. - **How it works:** `makeDraggable($('buddyBub'), null, 'wavelord_buddy_pos')` using `PointerEvent` (`setPointerCapture`), saving position in `localStorage` and clamping via `clampElementToViewport()`. - **Status:** Working
- **Feature:** Full App Collapse into Wave Buddy (`collapseToWaveBuddy()`) - **What it does:** Hides sidebar, welcome card, topbar, 3D/2D stage, topic panel, formula view, exit screen, and calculator, leaving ONLY the draggable Wave Buddy orb. - **How it works:** Adds `.is-minimized` to `html` & `body`, hides `#main`, `#sidebar`, `#exitScreen`, removes `.open` from `#fcalc` & `#buddyHub`, and triggers `window.AndroidMinimize.minimize()` if running inside Android. - **Status:** Working (Web verified; Android APK native build verified only by code inspection in CI workflow)
- **Feature:** Unified Wave Buddy Hub (`#buddyHub`) - **What it does:** Opens next to the orb with 4 top actions (**Talk to AI**, **Calculator**, **Return**, **Exit App**), quick question chips (`Why?`, `Real life`, `Step-by-step`, `Quiz me`, `Clear`), and multi-turn AI chat log. - **How it works:** `positionHubNearBubble()`, `toggleBuddyHub()`, `askBuddy()`, `maxApp()`, `exitApp()`, `openCalcFromHub()`. - **Status:** Working
- **Feature:** Floating Scientific Calculator (`#fcalc`) - **What it does:** Draggable overlay calculator with `sin`, `cos`, `tan`, `√`, `x²`, `(`, `)`, `π`, `log`, `^`, `%`, `ANS`, `DEG`/`RAD` toggle, Copy result, calculation history chips (`wavelord_calc_hist`), and **Ask Wave Buddy** (sends current expression to AI for step-by-step explanation). - **How it works:** `evalMathExpr()`, `commitCalc()`, `pushCalcHistory()`, `explainCalcWithBuddy()`. - **Status:** Working
- **Feature:** Voice Note (VN) Transcription to Text (`🎙️` + `📎`) - **What it does:** Transcribes spoken voice notes via live microphone recording OR uploaded audio files (`.ogg`, `.opus`, `.m4a`, `.mp3`, `.wav`, `.webm`) directly into the AI chat input box. - **How it works:** `toggleVoiceInput()` runs `SpeechRecognition || webkitSpeechRecognition` + `MediaRecorder`; `handleVnFileSelect()` reads uploaded audio; both call `transcribeAudioBlob()` -> `POST /api/transcribe` (`gemini-3.5-transcribe` with Groq `whisper-large-v3-turbo` fallback). - **Status:** Working (tested `POST /api/transcribe` returning `200` via Groq fallback; Gemini path depends on valid `GEMINI_API_KEY`)
- **Feature:** AI Read-Aloud TTS (`🔊 Voice Off/On`) - **What it does:** Reads Wave Buddy's responses aloud. - **How it works:** `speakText()` calls `POST /api/tts` (`gemini-3.8-flash-lite-tts`), and automatically falls back to browser `window.speechSynthesis` if `/api/tts` fails. - **Status:** Workaround (Gemini TTS endpoint returned `400`/`500` `Invalid JSON payload ... Unknown name "speechMetadata"` in this container's key/endpoint; browser `speechSynthesis` handles fallback)
- **Feature:** Offline Built-in Math Tutor (`buildLocalMathFallback()`) - **What it does:** Answers `% of`, simple linear equations (`ax + b = c`), `factors of N`, `is N prime`, natural word arithmetic (`plus`, `minus`, `times`, `divided by`, `squared`, `cubed`, `square root of`), and topic explanations/quizzes locally if the AI API fails. - **How it works:** Regex & `evalMathExpr()` parser + topic object `T[cur]` lookup. - **Status:** Working
- **Feature:** AeroLog In-App Error Logger (`#aeroBtn`, `#aeroModal`) - **What it does:** Captures runtime JS errors and unhandled promise rejections, displays `[Errors: N]` badge, and lets the user copy or email logs to `vireshsingh26@protonmail.com`. - **How it works:** `window.addEventListener('error' | 'unhandledrejection')`, persisted to `localStorage` (`wavelord_aerolog`, capped at 200 entries). - **Status:** Working
- **Feature:** Android System Overlay (`[[/overlay/MainActivity.java]]`, `[[/overlay/FloatingService.java]]`) - **What it does:** Minimizes the Android WebView into a draggable `TYPE_APPLICATION_OVERLAY` Wave Buddy bubble with a 4-button popup (**Talk to AI**, **Use Calculator**, **Return to App**, **Exit App**) and floating mini-WebView. - **How it works:** `AndroidMinimize.minimize()` starts `FloatingService`, and `FloatingService` exposes `AndroidOverlay` (`returnToApp()`, `exitOverlay()`). - **Status:** Half-done / Unverified on physical Android device in this environment (cannot compile Android APK inside web preview container; hardcoded `https://wavelord-math-lab.netlify.app/` URL; service lacks `startForeground()` notification call)
- **Feature:** Netlify Serverless AI Endpoint (`[[/netlify/functions/ai.js]]`) - **What it does:** Original serverless proxy to Groq `openai/gpt-oss-20b`. - **How it works:** Receives `{ persona, question, topic }` via POST and calls `api.groq.com`. - **Status:** Working (superseded locally by `[[/server.js]]` which mounts both `/api/ai` and `/.netlify/functions/ai`)

---

## 3. HOW IT WORKS - STEP BY STEP
1. **User does:** Opens Wavelord Math Lab, picks a topic from `#sidebar` (or searches/pins one), drags sliders in `#sl`, drags the 3D/2D canvas, or taps **⌄ Minimize** (`collapseToWaveBuddy()`).
2. **App does:** `select(id)` initializes default parameters `p`, draws the 3D scene (`solid`) or 2D canvas (`#c2`), updates `#hud` / `#res` / `#info`, and builds a quiz (`newQ()`). When **Minimize** is tapped, `#main`, `#sidebar`, `#exitScreen`, `#fcalc`, and `#buddyHub` are hidden, leaving only `#buddyBub` visible (and calling `AndroidMinimize.minimize()` on Android).
3. **AI does:** When the user types a question, taps a chip, clicks **Ask Wave Buddy** from the calculator, records a voice note (`🎙️`), or uploads an audio file (`📎`), the frontend posts audio to `/api/transcribe` (returning clean text) and then posts `{ persona, question, topic, context, history }` to `/api/ai`. The server normalizes chat history (`normalizeGeminiHistory()`), tries Gemini (`gemini-4-hydrogen`), falls back to Groq (`openai/gpt-oss-20b`) if `GROQ_API_KEY` is configured, and returns `{ answer, provider }`.
4. **Buddy / Overlay does:** On Web, tapping the draggable calculator orb (`#buddyBub`) opens `#buddyHub` positioned cleanly next to the orb via `positionHubNearBubble()`, giving instant access to **Talk to AI**, **Calculator**, **Return**, and **Exit App**. On Android, `[[/overlay/FloatingService.java]]` draws the floating orb over other apps and opens either the 4-button menu or a `WebView` loaded with `?open=buddy` or `?open=calc`.
5. **Result user sees:** Live interactive 3D/2D math graphics synced to sliders, step-by-step formula calculations, voice-to-text transcribed prompts with spoken/written AI answers (or offline math solutions), and a single clean floating Wave Buddy calculator icon when minimized.

---

## 4. THE BUDDY
- **Does this project have a floating buddy / bubble / overlay?** Yes
- **If yes: Name:** **Wave Buddy** (`#buddyBub` / `#buddyHub` on Web; `buddyBubble` in `FloatingService.java` on Android — merged from original two-bubble `MATH BUDDY` + `WAITER` design)
- **What does it do in THIS project:** Acts as the unified collapsed state of the entire app. Users drag the calculator-icon orb anywhere on screen and tap it to choose **Talk to AI** (text + voice-note transcription + read-aloud TTS), **Use Calculator** (floating scientific calculator with history & "Ask Wave Buddy"), **Return to App**, or **Exit App**.
- **Files for it:**
  - `[[/index.html]]` (DOM `#buddyBub`, `#buddyHub`, `#fcalc`; CSS `.buddy-orb`, `body.is-minimized`; JS `collapseToWaveBuddy()`, `toggleBuddyHub()`, `positionHubNearBubble()`, `makeDraggable()`)
  - `[[/overlay/FloatingService.java]]`
  - `[[/overlay/MainActivity.java]]`
  - `[[/AndroidManifest.xml]]`
- **How does it stay on screen / not get killed by Android:**
  - In `[[/AndroidManifest.xml]]`, `FloatingService` is declared with `android:foregroundServiceType="specialUse"` alongside `SYSTEM_ALERT_WINDOW` and `FOREGROUND_SERVICE` permissions.
  - In `[[/overlay/FloatingService.java]]`, it uses `WindowManager.LayoutParams.TYPE_APPLICATION_OVERLAY` (API 26+) / `TYPE_PHONE` (older APIs) with `PixelFormat.TRANSLUCENT` and `FLAG_NOT_FOCUSABLE` on the bubble (so underlying apps stay touchable) and `FLAG_NOT_TOUCH_MODAL` on the menu/mini-WebView.
  - **Gap found in code:** `FloatingService.java` does **not** currently call `startForeground(notificationId, notification)` in `onCreate()`, and `MainActivity.java` calls `stopService(new Intent(this, FloatingService.class))` inside `onResume()`. Without `startForeground()`, Android 8+ / 14+ can still kill the background service when memory is reclaimed.

---

## 5. THE AI BRAIN
- **Does it use AI?** Yes
- **What AI does in THIS project:** Chat / Voice (TTS Read-Aloud) / Transcribe (Live Mic & Uploaded Voice Notes)
- **List EVERY `netlify/functions/*.js` file and what it REALLY does:**
  - `[[/netlify/functions/ai.js]]`: Legacy Netlify serverless function (`exports.handler`) taking `{ persona, question, topic }` via `POST`, selecting either a "∑ Math Buddy" or "Teacher" system prompt, and calling `https://api.groq.com/openai/v1/chat/completions` with model `openai/gpt-oss-20b`, `temperature: 0.7`, `max_tokens: 800`, using `process.env.GROQ_API_KEY`. Does not handle conversation `history`, live `context`, audio transcription, or TTS. (In the Node/Express runtime via `[[/server.js]]`, requests to `/.netlify/functions/ai` are routed to `handleAiRequest` instead.)
- **Voice: Does it listen? Does it speak? Does it transcribe? Which function does it?**
  - **Listens & Transcribes:** Yes. In `[[/index.html]]`, `toggleVoiceInput()` starts browser `SpeechRecognition || webkitSpeechRecognition` for live captions while recording `MediaRecorder` (`audio/webm`), and `handleVnFileSelect()` accepts uploaded audio files (`.ogg`, `.opus`, `.m4a`, `.mp3`, `.wav`, `.webm`). Both pass audio to `transcribeAudioBlob()` -> `POST /api/transcribe` in `[[/server.js]]`, which calls `gemini-3.5-transcribe` (`@google/genai`) first and falls back to Groq Whisper (`whisper-large-v3-turbo`) if `GROQ_API_KEY` is set.
  - **Speaks:** Yes. In `[[/index.html]]`, `speakText()` sends text to `POST /api/tts` in `[[/server.js]]` (`gemini-3.8-flash-lite-tts`, voice `Kore`), and automatically falls back to browser `window.speechSynthesis` if `/api/tts` returns an error.
- **AI prompts / instructions found in code:**
  - In `[[/server.js]]` (`handleAiRequest`, lines 83–85):
    - Buddy (`persona !== 'teacher'`): `"You are Wave Buddy, a warm, encouraging, sharp AI math companion inside Wavelord Math Lab. You help with math, science, homework, formulas, and quick puzzles. Keep replies clear and concise (2-5 short sentences or clean bullet steps) so they read well inside a floating mobile overlay. Use real-world examples and show step-by-step working when asked. ${topicLine} ${contextLine}"`
    - Teacher (`persona === 'teacher'`): `"You are the Teacher in Wavelord Math Lab. Explain clearly with step-by-step working, one real-life example, and one short try-this prompt. ${topicLine} ${contextLine}"`
  - In `[[/server.js]]` (`/api/transcribe`, line 201): `"Transcribe this spoken voice note accurately into clean plain text. Return only the transcribed words."`
  - In `[[/server.js]]` (`/api/tts`, line 240): `speechMetadata: { style: 'Warm, clear, friendly tutor' }`
  - In `[[/netlify/functions/ai.js]]` (lines 23–25): Legacy `"∑ Math Buddy"` and `"Teacher"` prompts (no `context` or `history`).

---

## 6. TECH STACK
- **Frontend:** Vanilla HTML5, CSS3 (custom dark theme tokens `--bg:#070811`, `--ac:#a78bfa`, `--cyan:#22d3ee`), Google Fonts (`Plus Jakarta Sans`, `JetBrains Mono`), Vanilla ES6+ JavaScript, HTML5 2D Canvas, Web Speech API (`SpeechRecognition`, `speechSynthesis`), `MediaRecorder`, `localStorage`.
- **Backend / Functions:** Node.js (ESM `"type": "module"`), `express` (`^4.21.2`, `25mb` JSON limit, port `3000` on `0.0.0.0`), `@google/genai` (`^3.6.1`), legacy `[[/netlify/functions/ai.js]]`.
- **Android:** Native Java (`[[/overlay/MainActivity.java]]`, `[[/overlay/FloatingService.java]]`) with `WebView`, `JavascriptInterface`, `WindowManager` (`TYPE_APPLICATION_OVERLAY`), `WebChromeClient` runtime permission grants, `[[/AndroidManifest.xml]]`, packaged in CI via Capacitor 6 CLI + Gradle + Python `Pillow` (`[[/.github/workflows/build-apk.yml]]`).
- **3D / Other:** Three.js `r128` (`https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js`), PWA `[[/manifest.json]]`.
- **APIs / Keys needed:** `GEMINI_API_KEY` (primary Gemini chat/STT/TTS), `GROQ_API_KEY` (fallback chat `openai/gpt-oss-20b` & Whisper STT `whisper-large-v3-turbo`). Defined in `[[/.env.example]]`.

---

## 7. KEY FILES
- `[[/index.html]]` - Single-page frontend containing all CSS, 26 Math Topics, 9 Visual Studio sims, Three.js & 2D canvas engines, Formula Lab, Scientific Calculator, Wave Buddy calculator orb & hub, Voice Note recorder/uploader, TTS playback, offline solver, and AeroLog - Core UI & client engine of the entire app.
- `[[/server.js]]` - Express server serving static assets and implementing `/api/ai`, `/.netlify/functions/ai`, `/api/transcribe`, and `/api/tts` with Gemini + Groq fallback, history normalization, and JSON error sanitization - Bridges client to AI providers securely server-side.
- `[[/overlay/FloatingService.java]]` - Android `Service` creating one draggable Wave Buddy calculator bubble with a 4-option quick menu (**Talk to AI**, **Use Calculator**, **Return to App**, **Exit App**) and floating `WebView` - Powers the native Android floating overlay outside the app.
- `[[/overlay/MainActivity.java]]` - Android launcher `Activity` hosting full-screen `WebView`, granting `PermissionRequest` for mic audio, requesting `ACTION_MANAGE_OVERLAY_PERMISSION`, and exposing `window.AndroidMinimize.minimize()` - Entry point for the Android APK wrapper.
- `[[/AndroidManifest.xml]]` - Android manifest declaring `INTERNET`, `SYSTEM_ALERT_WINDOW`, `FOREGROUND_SERVICE`, `RECORD_AUDIO`, `MainActivity`, and `FloatingService` - Required for overlay drawing and voice recording in APK builds.
- `[[/.github/workflows/build-apk.yml]]` - GitHub Actions workflow installing deps, copying web assets into `www/`, syncing Capacitor Android, overwriting Java files from `overlay/` + `AndroidManifest.xml`, generating mipmap launcher icons from `icon-512.png`, and running `./gradlew assembleDebug` - Automated APK build pipeline.
- `[[/netlify/functions/ai.js]]` - Original Netlify Groq function kept for Netlify compatibility - Legacy AI endpoint.
- `[[/package.json]]` - Defines ESM Node runtime, `express` & `@google/genai`, and `dev`/`start`/`build`/`lint` scripts - Required to boot and validate the Node server.
- `[[/manifest.json]]` - PWA web manifest (`Wavelord Math Lab`, standalone portrait, `#07070f`, `icon-192.png`, `icon-512.png`) - Enables installable PWA metadata.
- `[[/.env.example]]` - Lists `GEMINI_API_KEY=` and `GROQ_API_KEY=` - Documents required secrets without leaking values.
- `[[/icon-192.png]]`, `[[/icon-512.png]]` - App icon artwork (dark navy 3D calculator with glowing cyan/purple sine wave screen and `W`, `∫`, `π`, `√`, `Σ`) - Used for PWA icons, APK launcher icons, and the draggable Wave Buddy orb.

---

## 8. BUGS + PROBLEMS + FIXES - TROUBLESHOOTING CODEX

### Problem #1: Missing `exitApp()` function caused uncaught runtime crash
**What happened:** Clicking the topbar Exit button threw `ReferenceError: exitApp is not defined`.
**Why it happened:** The original HTML `onclick="exitApp()"` handler had no corresponding JS function implementation.
**Fix that worked:** Implemented `exitApp()` in `[[/index.html]]`, stopping voice recording, calling `AndroidOverlay.exitOverlay()` or `AndroidMinimize.minimize()` on Android, and transitioning to a minimal exited state (`#exitScreen`) on Web.
**Fix that DID NOT work:** NOT IN FILES.
**Status:** Fixed
**File / line where it happens if known:** `[[/index.html]]` (`exitApp()` around line 1170)

### Problem #2: Minimize opened Calculator and "Ending Page" instead of collapsing to Wave Buddy
**What happened:** Minimizing left the calculator panel (`#fcalc`) and/or an exit screen visible over a dark/white background instead of collapsing cleanly to a single floating bubble. Also `background: transparent !important` on `html.is-minimized` caused a white-screen backdrop inside standard web browsers/iframes.
**Why it happened:** Topbar `⌄` previously called `collapseToCalc()` (which forced `#fcalc.open`), there were two competing bubbles (`buddyBub` and `waiterBub`), and `transparent` exposed the browser's white default canvas on non-Android webviews.
**Fix that worked:** Created `collapseToWaveBuddy()` which closes `#exitScreen`, `#fcalc`, and `#buddyHub`, applies `.is-minimized` to hide `#main` and `#sidebar`, and keeps ONLY `#buddyBub` visible. Scoped `background: transparent !important` strictly to `.android-overlay` while keeping a dark radial gradient (`#12152b` -> `#070811`) on Web.
**Fix that DID NOT work:** Setting `html.is-minimized, body.is-minimized { background: transparent !important }` unconditionally (noted even in original CSS comment: `transparent = white screen`).
**Status:** Fixed
**File / line where it happens if known:** `[[/index.html]]` lines 377–387, 1140–1168

### Problem #3: AI Companion failed with 400 error & leaked raw JSON into chat
**What happened:** Asking Wave Buddy questions failed with HTTP 400 errors and dumped raw JSON RPC error strings inside the chat bubble.
**Why it happened:**
1. `initChatGreeting()` seeded `chatHistory` with `{ role: 'model' }` first; sending a `model` turn first in `contents` violates Gemini `generateContent` turn ordering.
2. The container's `GEMINI_API_KEY` returned `API_KEY_INVALID` on Gemini endpoints while `GROQ_API_KEY` was valid.
3. Unparsed `err.message` strings containing nested Google RPC JSON were sent straight to `<small>`.
**Fix that worked:** Filtered greeting/fallback/thinking messages out of `priorHistory` in `[[/index.html]]`, added `normalizeGeminiHistory()` and `formatCleanAiError()` in `[[/server.js]]`, kept `gemini-4-hydrogen` primary with `GROQ_API_KEY` fallback (`openai/gpt-oss-20b`), and expanded offline `buildLocalMathFallback()`.
**Fix that DID NOT work:** Sending raw `chatHistory` directly to Gemini `generateContent`.
**Status:** Fixed (tested `POST /api/ai` returning HTTP `200`)
**File / line where it happens if known:** `[[/server.js]]` lines 29–68, 87–166; `[[/index.html]]` lines 1560–1610

### Problem #4: Gemini TTS (`gemini-3.8-flash-lite-tts`) rejected payload in runtime container
**What happened:** Testing `POST /api/tts` returned HTTP `500` wrapping Google 400 `"Invalid JSON payload received. Unknown name \"speechMetadata\" at 'contents[0].parts[0]': Cannot find field.\nInvalid JSON payload received. Unknown name \"speechConfig\" at 'generation_config': Cannot find field."`
**Why it happened:** The active `GEMINI_API_KEY` / endpoint in this runtime environment rejects `speechMetadata` and `speechConfig` fields on `generateContent`.
**Fix that worked:** `speakText()` in `[[/index.html]]` automatically falls back to browser `window.speechSynthesis` whenever `/api/tts` fails, and `formatCleanAiError()` unwraps nested JSON error messages cleanly.
**Fix that DID NOT work:** Direct unary call to `/api/tts` without a compatible AI Studio Gemini key/endpoint.
**Status:** Workaround (browser `speechSynthesis` works; Gemini `/api/tts` returns 500 with current container key)
**File / line where it happens if known:** `[[/server.js]]` lines 242–290; `[[/index.html]]` lines 1270–1300

### Problem #5: Touch dragging did not rotate 3D Three.js stage on mobile
**What happened:** Mouse orbit worked on desktop, but touch dragging the 3D scene on mobile phones didn't rotate the camera.
**Why it happened:** Original orbit handler read `e.movementX` / `e.movementY`, which are missing or `0` on touch `PointerEvent`s.
**Fix that worked:** Tracked `lastPtrX` and `lastPtrY` on `pointerdown` and computed `dx = e.clientX - lastPtrX`, `dy = e.clientY - lastPtrY` on `pointermove`, plus `wheel` zoom.
**Fix that DID NOT work:** Using `e.movementX` / `e.movementY`.
**Status:** Fixed
**File / line where it happens if known:** `[[/index.html]]` lines 1690–1715

### Problem #6: Android overlay still spawned two separate bubbles ("MATH BUDDY" + "WAITER")
**What happened:** `FloatingService.java` created two independent bubbles (`buddyView` and `waiterView`) instead of one unified Wave Buddy friend.
**Why it happened:** Legacy Java code hadn't been updated when the web UI merged Math Buddy and Calculator into Wave Buddy.
**Fix that worked:** Rewrote `[[/overlay/FloatingService.java]]` into one draggable Wave Buddy calculator orb opening a 4-button quick card (**Talk to AI**, **Use Calculator**, **Return to App**, **Exit App**) + added `RECORD_AUDIO` to `[[/AndroidManifest.xml]]` and `WebChromeClient` permission grants to `[[/overlay/MainActivity.java]]`.
**Fix that DID NOT work:** NOT IN FILES.
**Status:** Fixed in source (uncompiled locally because APK build runs in GitHub Actions)
**File / line where it happens if known:** `[[/overlay/FloatingService.java]]` lines 40–225

### Problem #7: Android `FloatingService` missing `startForeground()` & hardcoded external Netlify URL
**What happened:** `FloatingService` declares `foregroundServiceType="specialUse"` in `AndroidManifest.xml`, but never calls `startForeground()` in Java, and both Java files hardcode `https://wavelord-math-lab.netlify.app/`. Meanwhile `build-apk.yml` copies only `index.html` and `manifest.json` into `www/` (missing `icon-192.png` and Capacitor plugins from `package.json`).
**Why it happened:** Migration to Node/Express removed `@capacitor/*` packages from `package.json`, while the Android wrapper still points at the Netlify URL rather than local assets or the new Node server URL.
**Fix that worked:** Documented only — NOT YET FIXED in CI/Java.
**Fix that DID NOT work:** NOT IN FILES.
**Status:** Still Broken / Half-done (for APK builds)
**File / line where it happens if known:** `[[/overlay/FloatingService.java]]` lines 25, 45; `[[/overlay/MainActivity.java]]` lines 67–71; `[[/.github/workflows/build-apk.yml]]` lines 28–35; `[[/package.json]]`

---

## 9. WHAT'S MISSING / TODO / NEXT STEPS
- Add `startForeground(...)` + `NotificationChannel` inside `[[/overlay/FloatingService.java]]` so Android 8–15 cannot silently kill the floating Wave Buddy service while minimized.
- Point `[[/overlay/MainActivity.java]]` and `[[/overlay/FloatingService.java]]` to the deployed Node server URL (instead of `wavelord-math-lab.netlify.app`, which lacks `/api/transcribe` and `/api/tts`), and restore `@capacitor/*` dev/build step or copy `icon-192.png` in `[[/.github/workflows/build-apk.yml]]` if building APKs.
- Set a valid `GEMINI_API_KEY` in environment / Secrets so `gemini-4-hydrogen`, `gemini-3.5-transcribe`, and `gemini-3.8-flash-lite-tts` work natively without falling back to Groq or `speechSynthesis`.
- Add `sw.js` (Service Worker) so offline caching works seamlessly as a full PWA.
- **What would make this project DONE:** Running a GitHub Actions APK build with `startForeground()` + updated backend URL + verified physical Android overlay test (drag, minimize, VN mic recording, return, exit) and configuring a valid `GEMINI_API_KEY`.

---

## 10. SECRETS / VALUE
- **What is clever / unique about THIS project that I should reuse in other projects:**
  - **Single-Orb Full Collapse Pattern:** Collapsing an entire multi-panel 3D/2D app into one draggable icon-branded orb (`#buddyBub`) that swaps between dark ambient web mode and `.android-overlay` transparent mode using the same HTML/JS codebase.
  - **Dual-Path Voice Note Transcription:** Pairing real-time `SpeechRecognition` with `MediaRecorder` + audio file upload (`📎`) through one shared `transcribeAudioBlob()` -> `/api/transcribe` pipeline so voice-to-text works even when browser Speech API or mic permissions fail.
  - **AeroLog Self-Diagnostics:** Lightweight `window.onerror` + `unhandledrejection` ring buffer (`200` items in `localStorage`) with one-tap Copy / Email support export.
- **What code / idea / prompt from here can be copied to other projects:**
  - `normalizeGeminiHistory()` + `formatCleanAiError()` in `[[/server.js]]` (prevents `model`-first Gemini errors and raw JSON error leaks).
  - `makeDraggable(el, handle, saveKey)` + `clampElementToViewport()` + `positionHubNearBubble()` in `[[/index.html]]` (clean viewport-safe dragging & smart hub placement above/below the orb).
  - `buildLocalMathFallback()` regex/expression parser + Three.js 1/3 ghost-comparison volume visuals (`cone` inside ghost `cylinder`, `pyramid` inside ghost `box`).
- **What should I NEVER do again based on this project:**
  - Never use `background: transparent !important` unconditionally for web minimize states — browsers show a stark white canvas underneath; scope transparency strictly to native Android overlay classes.
  - Never use `e.movementX` / `e.movementY` for pointer dragging if mobile touchscreens matter.
  - Never allow `chatHistory[0]` to be `role: 'model'` when sending conversation arrays to Gemini.
  - Never inspect only `package.json` or `node --check server.js` on a single-HTML-file app — always parse and `vm.Script`-validate inline `<script>` blocks in `[[/index.html]]`.

---

## 11. STATUS
- **Status:** Working (Web app + Node backend + Wave Buddy collapse + AI chat + VN transcription working live; Android APK overlay files updated but not compiled/tested on Android hardware here)
- **How complete:** 85%
- **Last known state:** `GET /` (`200`), `GET /icon-192.png` (`200`), `POST /api/ai` (`200` via Groq fallback), and `POST /api/transcribe` (`200` via Groq Whisper fallback) all pass live on port `3000`; `node --check server.js` and inline `<script>` `vm.Script` validation pass with zero errors. `POST /api/tts` returns `500` with the container's current `GEMINI_API_KEY`, mitigated automatically by browser `window.speechSynthesis` fallback.

---

## 12. LINKS
- Related to: `[[MASTER_CODEX]]` - Previous architecture codex in this repo (superseded/aligned by this file)
- Related to: `[[/overlay/FloatingService.java]]` - Native Android floating Wave Buddy service
- Related to: `[[/server.js]]` - Express + Gemini/Groq AI & Voice Note server
- Related to: `[[/.github/workflows/build-apk.yml]]` - Capacitor Android APK CI builder

---

## AI & CODER SKILLSET EXTRACTED FROM THIS PROJECT
1. **Cross-Boundary Minimize State Architecture (Web + Android WebView):** Separating visual collapse (`body.is-minimized` hiding workspace DOM while keeping a single viewport-clamped orb) from native OS window collapse (`AndroidMinimize` / `AndroidOverlay` bridges + `.android-overlay` transparency scoping).
2. **Resilient Multi-Provider AI & Voice Pipeline Design:** Normalizing LLM turn-order invariants (`normalizeGeminiHistory`), sanitizing nested provider JSON failures (`formatCleanAiError`), layering fast local deterministic fallbacks (`buildLocalMathFallback`), and combining live Web Speech + `MediaRecorder` + file-upload Voice Notes into one `/api/transcribe` contract.
3. **Mobile-First Pointer & Canvas Engineering:** Writing touch-safe `PointerEvent` delta tracking (`lastPtrX`/`lastPtrY` instead of `movementX`), `setPointerCapture`, `dpr`-scaled 2D/Three.js resize loops, and dynamic popup anchoring (`positionHubNearBubble`) so floating hubs never clip off phone screens.
4. **Full-Stack Verification Discipline for Monolithic HTML SPAs:** Catching silent inline `<script>` syntax failures using Node `vm.Script` extraction alongside `node --check server.js` and end-to-end audio-buffer endpoint smoke tests.
5. **Android Overlay Diagnostics:** Recognizing when a manifest (`foregroundServiceType="specialUse"`, `SYSTEM_ALERT_WINDOW`, `RECORD_AUDIO`) needs matching `startForeground()` lifecycle calls, `WebChromeClient` runtime permission forwarding, and synchronized URL/asset paths across Capacitor CI builds.
