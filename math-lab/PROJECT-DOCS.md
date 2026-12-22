# [[Wavelord Math Lab]] — PROJECT-DOCS (Codex)

> **Author:** Viresh Singh / Wavelord — Tunapuna, Trinidad  
> **Date:** Dec 22, 2026  
> **Tagline:** "Math is Music. Math is Art. Made purely using maths and code. No AI images. No MP3s. Just functions."  
> **Status:** **Untested** — stays `Untested` until verified on Android Chrome phone. Do NOT mark as Working.

---

## 1. What Is It?
- **What it does:** Wavelord Math Lab is a single-page web application (HTML + Canvas 2D + Web Audio API) combining three interactive labs with zero external assets: **Music Lab** (Hear the Maths), **Visual Lab** (See the Maths), and **Story Mode — Dual Blades: A Story in Six Chapters** (Play the Maths).
- **Problem it solves:** Demonstrates real-time math synthesis and procedural visual art directly on a phone browser with no PNGs, no MP3s, no AI image APIs, no `srcdoc` iframes, and no SuperCode blob-download blockers.
- **Who is it for:** Mobile-first learners, math/creative-coding viewers, and Wavelord fans exploring Fourier synthesis, FM synthesis, fBm noise, Bezier curves, and pixel art shaders.
- **Why it was built:** To unify the three standalone HTML experiments into one clean, directly-merged section inside the main Wavelord app (`/math-lab/index.html`).

---

## 2. Features
- **Landing (3 Doors):**
  - Door 1: `🎵 Math Music — Music Lab` with live animated multi-harmonic idle sine waveform (never a flat line when audio is off).
  - Door 2: `🎨 Math Visuals — Visual Lab` with live mini Mirror Lagoon preview.
  - Door 3: `🎬 Dual Blades Game — Story Mode` with live Chapter 1 thumbnail ("Ch1: Dual Blades, Four Seasons").
  - Bottom safe-area nav bar (`env(safe-area-inset-bottom)`) that never overlaps titles on Android.
- **Music Lab (FILE 1 — scoped direct merge):**
  - 13 Web Audio math sounds: Heartbeat, Water Drop Plink, Police Siren, Arpeggio, Lift/Drop/Loop, Piano Tuning, Distortion, Infinite Wiggle, Black Hole Chirp, Fourier Square, FM Synthesis, Karplus-Strong String, Xenakis Stochastic.
  - 6 EDM modes (`boss` Final Boss 140 BPM k27, `dual` Dual Blades 95 k18, `dnb` Drum & Bass 174, `house` House 128, `hard` Hardstyle 150, `dub` Dubstep 140) + `you` ("Your Wave").
  - 5 sliders: BPM (`b`), Distortion k (`k`), Filter cutoff Hz (`c`), Volume (`v`), Swing % (`s`).
  - Draw-To-Play canvas (256 samples -> 64 Fourier harmonics via `createPeriodicWave`).
  - Safe recursive-descent math parser (no `eval`).
  - Presets (Clear, Randomize, Sine, Square, Saw, Heartbeat, Distortion), Share Link hash encoding, 4 visualizer views (`3D`, `2D`, `Spiral`, `Spectrum`), live spectrum strip, keyboard shortcuts `1–9` and `Space`.
- **Visual Lab (FILE 2 + scenes from FILE 3 + NEW Underwater Reef — Lakeside REMOVED):**
  - **8 scenes total** (Lakeside tree + swing + lake **completely removed**):
    1. Mirror Lagoon (Summer / Winter / Spring / Dusk, stone Bezier arch, waterfall/icicles, crystal pillars, 7 floating lanterns, glints 220/6/126)
    2. Mountain + Floating Islands (fBm ridges, 4 bobbing islands, sunset/moon, 29 falling leaves)
    3. City Rain Night (buildings, neon `MATH`/`SIN`/`PI`/`FREQ` flicker on kick pulse, lit window hash flicker, 3 cars headlights, 3 walking silhouettes, rain/snow, puddle reflection)
    4. Desert Dunes (fBm dunes, cacti, heat shimmer sin distortion, sandstorm, oasis pool + swaying palm)
    5. Aurora Forest (sin + fBm green/purple/cyan aurora, 80 stars, pine trees, snow, reflection)
    6. Daisy Field (moon 100%, 1200 5-petal cos/sin daisies, fBm wind gusts, 30 fireflies)
    7. Bridge Sunset — Wavelord Arch Bridge (3 Bezier arches, 14 cars, lit windows count, 5 birds, 1 boat, sun reflection)
    8. **Underwater Reef (NEW)** (6 god rays, 5 fish with sin-wagging tails, 3 recursive coral branches, 8 swaying seaweed strands, 28 rising bubbles, fBm seabed)
  - Styles: **Pixel (DEFAULT)**, Halftone, Ascii (`80×34` grid = 2,720 cells), Math (wireframe).
  - Visual-Lab-ONLY Density layer: 80 stars, 3 fBm clouds, 3 sin-flapping birds, water ripple lines every 4px, 50 micro-glint pixels.
  - Sliders: Wind, Time of Day, Speed, Pixel/dot size.
  - Auto cycle, Pause/Play, Show code toggle, Learn formulas panel, HUD counts, `[HQ Screenshot]` button.
- **Story Mode — Dual Blades: A Story in Six Chapters (FILE 3):**
  - Exact pixel sprites kept (`HERO`, `WIL`, `RIV`, stepped diagonal `blade`s — NOT Bezier polygons).
  - Rival height matches Wavelord (both 24 rows). Willow scale in Finale = `2x` (same as Ch1).
  - All 6 chapters, exact dialogue & choices, Ch3 `Fight` (10s tense 120 BPM k=30) vs `Talk` remembered in Ch4, Ch4 `Melt` (5s Winter→Spring blend, glints `6→126`, music `60→95 BPM`) vs `Freeze`, Ch6 3 Finale endings.
  - All 8 `story_*` Web Audio modes (`summer`, `autumn`, `city`, `tense`, `winter`, `spring`, `desert`, `aurora`).
  - Added: **`[HQ Screenshot]`** (1280×720, Pixel 2px, grain `0.12`, 3-pass bloom, vignette `20%`, contrast `1.25x`, saturate `1.3x`, 3s `"HQ - Screenshot Now"` + `[Resume]`), **Music Toggle** (`🔊`/`🔇` top-right safe-area), **`Back to Lab`** button (bottom nav, stops audio, returns to Landing).
  - Live colour grading: contrast `1.15x`, saturate `1.2x`, true blacks `#000000`, vignette `15%`, film grain `0.08` every 3rd frame.
  - 3-pass Glow / Bloom: large `0.15` r=20px, medium `0.30` r=8px, core `1.0`.
  - **ASCII FPS Fix:** `80×34` grid (`2,720` cells, down from `107×45 = 4,815`), glyph canvas cache, dirty-cell caching, and every-2nd-frame draw on mobile.

---

## 3. How It Works (Step by Step)
1. User taps one of the 3 **Math Lab** doors in the main app sidebar (`/index.html` → `/math-lab/index.html#music|#visual|#story`) or opens `/math-lab/index.html` directly.
2. Direct DOM view routing (`WLM.showView`) activates only the chosen module (`LANDING`, `MUSIC`, `VISUAL`, or `STORY`) and stops inactive `requestAnimationFrame` loops and Web Audio schedulers.
3. Music Lab synthesizes waveforms live on the audio clock via a 25ms lookahead scheduler; Draw-To-Play computes a 64-harmonic DFT for `createPeriodicWave`.
4. Visual Lab draws at `320×180` logical coords onto `640×360` offscreen buffer, downscales to `160×90` (Pixel default) / Halftone / `80×34` ASCII / Math wireframe, then applies live colour grading, grain, and vignette.
5. Story Mode runs an async chapter coroutine with typewriter dialogue (30ms/char), tap-to-advance, interactive choices, quantized 16-color Bayer dithering, pixel sprites, and Web Audio `story_*` tracks.

---

## 4. The Buddy
- **Does Math Lab have a floating buddy / overlay?** **No Buddy** inside `/math-lab/index.html` (it is a clean standalone web module).
- The parent Wavelord app (`/index.html`) still retains its Wave Buddy calculator orb separately.

---

## 5. The AI Brain
- **Does Math Lab use AI?** **No AI inside the app.** Zero LLM calls, zero AI images, zero MP3s.
- **Provenance:** Original modules were written by Claude; combined and wired into this repo by Gemini per Master Doc spec.

---

## 6. Tech Stack
- **Markup / UI:** HTML5, CSS3 (`env(safe-area-inset-*)`, glassmorphism, neon cyber palette `#050010 / #00FFFF / #A100FF / #FFDD00 / #FF0055`).
- **Logic:** Vanilla ES6+ JavaScript, scoped IIFEs (`WLM`, `MUSIC`, `VISUAL`, `STORY`, `LANDING`) to eliminate global collisions.
- **Graphics:** HTML5 Canvas 2D (low-res offscreen buffers, `imageSmoothingEnabled = false`, 3-pass radial bloom, pre-baked grain tile, Bayer 2×2 palette quantization, glyph cache).
- **Audio:** Web Audio API (`AudioContext`, `OscillatorNode`, `WaveShaperNode`, `BiquadFilterNode`, `DynamicsCompressorNode`, `AnalyserNode`, `createPeriodicWave`).
- **Host:** Express static server (`server.js`) inside the Wavelord app.

---

## 7. Key Files
- `/math-lab/index.html` — Combined direct-merge Math Lab (Landing + Music Lab + Visual Lab + Story Mode; zero iframes, zero `srcdoc`).
- `/math-lab/PROJECT-DOCS.md` — This 14-section Codex document (Status: `Untested`).
- `/index.html` — Main Wavelord app; sidebar `buildNav()` now includes the **Math Lab** section with 3 direct door links right next to **Visual Studio**.
- `/public/assets/aistudio/mathparty_09a1b91f.html` — Source FILE 1 (Music Lab).
- `/public/assets/aistudio/mathvisuals-2_6b72672e.html` — Source FILE 2 (Visual v3).
- `/public/assets/aistudio/wavelord-story-mode-1_f179146c.html` — Source FILE 3 (Story Mode).
- `/public/assets/aistudio/MASTER-DOC_e798c9a3.md` — Authoritative combination spec and corrections.

---

## 8. Bugs + Fixes (Troubleshooting Codex)

### Problem #1: MENU pill overlapped title on Android
- **What happened:** Top floating MENU pill covered the title on narrow Android viewports.
- **Fix applied:** Moved navigation to fixed bottom bar with `env(safe-area-inset-bottom)` and added `env(safe-area-inset-top)` padding on body/header.
- **Status:** Untested on phone (applied in `/math-lab/index.html`).

### Problem #2: Halftone 2–8 fps on phone
- **What happened:** Per-dot Canvas arcs with full-res sampling stalled mobile GPUs.
- **Fix applied:** Batch dots per color bucket using `Path2D` and keep **Pixel** as the Visual Lab default (`160×90`).
- **Status:** Untested on phone.

### Problem #3: ASCII 14–15 fps (`107×45 = 4,815` cells)
- **What happened:** Drawing 4,815 individual glyphs per frame dropped mobile FPS to ~14–15 fps.
- **Fix applied:** Lowered ASCII grid to **`80×34` (`2,720` cells)** — NOT `100×50` (5,000 cells, which would be worse). Added glyph canvas caching, dirty-cell skipping in Story Mode, and every-2nd-frame drawing on mobile (`innerWidth <= 760`).
- **Status:** Untested on phone (target: 25+ fps).

### Problem #4: City Rain Night 13 fps
- **What happened:** Heavy per-frame gradients and excessive draw calls slowed City scene.
- **Fix applied:** Optimized puddle reflection slice, reduced redundant blurs via 3-pass bloom helper, and capped rain particles.
- **Status:** Untested on phone.

### Problem #5: Mirror Lagoon 9 fps
- **What happened:** Full-pixel per-row reflection loop + high particle count tanked FPS.
- **Fix applied:** Switched reflection to 2px strips from the low-res offscreen buffer and scaled offscreen resolution to `160×90` on Pixel default.
- **Status:** Untested on phone (target: 25+ fps).

### Problem #6: Save / `srcdoc` iframe blocked in SuperCode
- **What happened:** SuperCode on Android blocked blob downloads and `srcdoc` iframe wrappers.
- **Fix applied:** Direct single-file merge into `/math-lab/index.html` with NO iframes, NO `srcdoc`, NO `build.html`, NO file picker, and NO Save button.
- **Status:** Implemented (Untested on phone).

### Problem #7: Rival boxy / height mismatch
- **What happened:** `RIV` sprite had 23 rows vs `HERO` 24 rows, making Rival appear shorter/boxier.
- **Fix applied:** Padded `RIV` pixel matrix to 24 rows so Rival matches Wavelord height exactly.
- **Status:** Untested on phone.

### Problem #8: Sword rendered like a flat line
- **What happened:** Diagonal blades lost stepped pixel character if drawn with vector paths.
- **Fix applied:** Kept stepped diagonal pixel `blade()` helper intact with gold (`#FFD23F` / `#ffaa00`) and ice (`#8FE8FF` / `#00FFFF`) plus 3-pass glow.
- **Status:** Untested on phone.

### Problem #9: Willow tiny in Ch6 Finale
- **What happened:** `aurora()` set `Z = style=='ascii'?2:1`, shrinking Willow in Pixel mode compared to ASCII/Ch1.
- **Fix applied:** Passed explicit `scale = 2` to `willow()` in both Ch1 Mirror Lagoon and Ch6 Aurora Forest Finale.
- **Status:** Untested on phone.

### Problem #10: Visual Lab Lakeside removed + Underwater Reef missing
- **What happened:** FILE 2 contained Lakeside (tree + swing + lake) and lacked Underwater Reef plus the 5 Story scenes.
- **Fix applied:** Removed `drawLakeside`, `tree`, `LIMBS`, `strands`, `leaves`, `butterfly`, `swingDeg`. Ported Mirror Lagoon, Desert Dunes, Aurora Forest, Daisy Field, and Bridge Sunset from FILE 3. Built **Underwater Reef** NEW.
- **Status:** Untested on phone.

---

## 9. TODO / Next Steps
- Test all flows on physical Android Chrome device (safe-area, touch, audio unlock, FPS).
- Record real device FPS numbers for Pixel, Halftone, and `80×34` ASCII across Mirror Lagoon, City Rain Night, and Underwater Reef.
- Verify Story Mode Ch3 `Fight` (10s tense) and Ch4 `Melt` (5s `60→95 BPM` + `6→126` glints).
- Push `/math-lab/` and `/index.html` changes to Git branch `feature/math-lab-combined` (once synced with local Git repo) and merge to `main` only after phone testing passes.

---

## 10. Secrets / Value
- **Techniques learned from `@dwcminh.ascii lakeside.py`:** Bezier curves, film grain, `smooth()` easing, sparkle thresholds (`sin(x+t) > 0.99`), `sin+sin` sway, halftone dot sizing, live HUD counts, and live code-on-screen.
- **Reusable pattern:** Low-res offscreen canvas (`160×90`) + `imageSmoothingEnabled = false` + pre-baked 128×128 grain tile + `Map` glyph cache for crisp retro visuals at mobile speeds.
- **How to add a new Story chapter:** Inside `STORY.story()`, copy one `await chapter(title, sceneFn, castFlags, musicKey, season)` block, add dialogue with `await say(...)` and choices with `await pick(...)`.
- **How to add a new Visual scene:** Add a `drawX(t)` function inside `VISUAL`, register it in the `SCENES` array with `{ name, opts, draw, tod, formula }`.

---

## 11. Status
- **Status:** **Untested**
- **Complete (code):** 100% combined; phone verification pending.
- **Last known state:** Served cleanly at `/math-lab/index.html` and linked directly from `/index.html` sidebar under **Math Lab**.

---

## 12. Links
- Related: [[Wavelord-Math-Lab-Audio]]
- Related: [[Wavelord-Math-Lab-Visual]]
- Related: [[Tech Stack - My Brain]]

---

## 13. Skills Learned
- Scoped IIFE modularization to merge 3 overlapping single-file HTML/Canvas apps without namespace collisions.
- Mobile Canvas 2D FPS budgeting: downscaling ASCII grids from `107×45` to `80×34`, glyph caching, dirty-cell updates, and every-2nd-frame throttling.
- Procedural Web Audio synthesis (tanh waveshaper, Chowning FM, Karplus-Strong plucked string, Xenakis stochastic grains, DFT wavetable via `createPeriodicWave`).
- Android Chrome safe-area UX (`env(safe-area-inset-top)` / `env(safe-area-inset-bottom)`) and direct merge vs `srcdoc` iframe avoidance.

---

## 14. Combine Notes
- Combined directly from `mathparty_09a1b91f.html`, `mathvisuals-2_6b72672e.html`, `wavelord-story-mode-1_f179146c.html`, and `MASTER-DOC_e798c9a3.md`.
- Zero `iframe` / `srcdoc` / `build.html` / file picker / Save button used.
- Visual Lab Density layer is strictly scoped to `VISUAL` and does NOT alter `STORY` layouts.
- Do NOT flip Status from `Untested` to `Working` until tested on Android Chrome.

---

## Test Checklist (Unchecked — Untested on Phone)
- [ ] Landing -> 3 doors open, no MENU overlap
- [ ] Music Lab -> play, Draw-To-Play, sliders (BPM, k, cutoff, volume, swing), Share
- [ ] Visual Lab -> 8 scenes (NO Lakeside, Underwater NEW works), Pixel default, Pixel/Halftone/Ascii/Math toggle, HUD counts, Learn panel
- [ ] Story Mode -> Play all 6 chapters, Fight vs Talk, Melt vs Freeze, 3 Finale endings, HQ Screenshot, Music Toggle, Back to Lab, FPS (Pixel 25+, ASCII 25+ after 80x34 fix)
- [ ] Phone: Android Chrome, touch, safe-area
