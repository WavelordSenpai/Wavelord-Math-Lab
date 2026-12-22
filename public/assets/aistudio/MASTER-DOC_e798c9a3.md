# MASTER DOCUMENT - Wavelord Math Lab
# For Gemini: Combine 3 files into 1 final app. Use attached files as source of truth.
# Author: Viresh Singh / Wavelord - Tunapuna, Trinidad
# Date: Dec 22, 2026
# Tagline: "Math is Music. Math is Art. Made purely using maths and code. No AI images. No MP3s. Just functions."
# Status: Untested - stays Untested until tested on my phone. Do NOT mark as Working.

## CORRECTIONS - THESE OVERRIDE EVERYTHING BELOW

### FILE 1, Music Lab
- 13 sounds: Heartbeat, Water Drop, Police Siren, Arpeggio, Lift/Drop/Loop, Piano Tuning, Distortion, Infinite Wiggle, Black Hole Chirp, Fourier Square, FM Synthesis, Karplus-Strong, Xenakis.
- 6 modes: Final Boss 140 BPM k27, Dual Blades 95 k18, Drum & Bass 174, House 128, Hardstyle 150, Dubstep 140. Plus "Your Wave".
- Sliders: BPM, k, filter cutoff, volume, swing.
- The story_* music modes are in FILE 3, not FILE 1. Do NOT look for them in FILE 1.

### FILE 2, Visual v3
- Has only 3 scenes: Lakeside (tree + swing), Mountain, City.
- Styles: Halftone (default), Pixel, Ascii, Math.
- REMOVE Lakeside completely. Do NOT keep tree + swing + lake.
- Take Mirror Lagoon, Desert, Aurora, Daisy Field and Bridge from FILE 3 and put them into Visual Lab.
- Underwater does NOT exist in FILE 2 or 3. Build it NEW for Visual Lab (see Section 5).
- Make Pixel the default in Visual Lab, NOT Halftone.

### FILE 3, Story Mode
- Pixel 160x90 on phone. ASCII grid 107x45.
- Characters and swords are pixel sprites, NOT Bezier or polygons. Keep them as pixel sprites. Do NOT convert them to Bezier / smooth polygons.
- No HQ Screenshot, Music toggle or Back to Lab button yet. ADD them (see Section 7).
- ASCII FPS: try an 80x34 grid. Do NOT use 100x50 - that would be MORE cells than now (107x45 = 4,815 cells, 100x50 = 5,000 cells). 80x34 = 2,720 cells, that's the fix.

### GENERAL
- You MAY edit code to remove Lakeside, add Underwater, and do Section 7 fixes. Editing is allowed for those.
- Merge DIRECTLY. Do NOT use srcdoc iframes. SuperCode on phone blocks blob download + srcdoc. Direct merge only.
- Section 7 "Density" applies to Visual Lab ONLY. Do NOT change Story layouts.
- Status stays "Untested" until tested on my phone.

## 1. WHAT IS THE PROJECT?
Wavelord Math Lab is a single-page web app (HTML + Canvas 2D + Web Audio) showcasing 3 things:
1. MUSIC LAB - Hear the Maths
2. VISUAL LAB - See the Maths
3. STORY MODE - Play the Maths (combined, cinematic, 6 chapters)
Everything generated live by maths: Fourier, FM synthesis, fBm noise, Bezier curves, sin+sin, hash noise, smooth() easing. No PNGs, no MP3s, no AI images.
Target: Android Chrome, phone-only, mobile-first, touch-friendly.

## 2. THE 3 FILES TO COMBINE (attached)
- FILE 1: Music Lab - WORKS, tested
- FILE 2: Visual v3 - WORKS, tested, sparkles 220 / 6
- FILE 3: Story Mode - WORKS, tested, 6 chapters, Pixel/Halftone/ASCII
Read attached files. Keep code intact except where Corrections above allow editing. Merge directly, no iframes. Deliver ONE file: `wavelord-math-lab-final.html` + `PROJECT-DOCS.md`

## 3. FILE 1 - MUSIC LAB
Source: @thel.ab67 reel (Math Phonk), Fourier, Chowning FM, Xenakis.
Engine: Web Audio API, master gain, analyser for waveform.
13 sounds: Heartbeat, Water Drop, Police Siren, Arpeggio, Lift/Drop/Loop, Piano Tuning, Distortion, Infinite Wiggle, Black Hole Chirp, Fourier Square, FM Synthesis, Karplus-Strong, Xenakis.
6 modes: Final Boss 140 BPM k27, Dual Blades 95 k18, Drum & Bass 174, House 128, Hardstyle 150, Dubstep 140. Plus "Your Wave".
Sliders: BPM, k, filter cutoff, volume, swing.
Features: Draw-To-Play (draw waveform -> FFT -> sound), Share link (URL encodes settings), Presets.
Bug fixed: MENU pill overlapped title on Android - fix = nav at bottom with safe-area padding env(safe-area-inset-bottom).

## 4. FILE 2 - VISUAL LAB - AFTER CORRECTIONS
Original FILE 2 had: Lakeside (tree+swing), Mountain, City. REMOVE Lakeside completely.
Final Visual Lab scenes (8 total):
1. Mirror Lagoon (from FILE 3): stone arch (Bezier), waterfall left (sin curves), crystal pillars right (polygons + fBm), floating lanterns (glowing circles, sin bob), water reflection sin distortion. Summer: turquoise, lanterns warm yellow, glints 220. Winter: frozen, waterfall = icicles, lanterns ice-blue, glints 6. Spring: green, lanterns pink, glints 126. HUD: lanterns 7, waterfall flowing/frozen, glints.
2. Mountain + Floating Islands (from FILE 2 + FILE 3): fBm mountains, floating islands (polygons + sin bob), sunset, 29 falling leaves.
3. City Rain Night (from FILE 2 + FILE 3): buildings, neon MATH/SIN/PI/FREQ, lit windows flicker hash(i + floor(t*2)), street, 2-3 cars headlights, 3 walking silhouettes sin walk, rain slanting, puddle reflections, moon + clouds.
4. Desert Dunes (from FILE 3): dunes fBm, cactus, sun heat shimmer sin distortion, sandstorm particles, oasis palm (recursive branches).
5. Aurora Forest (from FILE 3): aurora waves gradient green/purple sin, 80 stars, pine trees (NOT lakeside tree), snow, reflection.
6. Daisy Field (from FILE 3): moon 100%, daisies 1000+ (5 petals sin each), grass wind gusts, clouds, fireflies.
7. Bridge Sunset - Wavelord Arch Bridge (from FILE 3): stone arches like Mirror Lagoon, cars 14, windows 32, birds 5, boat 1, sun reflection.
8. Underwater Reef - BUILD NEW: god rays (light beams), 5 fish (sin tails), coral branches, bubbles, seaweed sin sway. No existing code - build from same techniques: fBm, sin+sin, Bezier, hash.
Styles: Pixel (DEFAULT now), Halftone, Ascii, Math. Pixel = 160x90 on phone, imageSmoothingEnabled=false. ASCII grid = 107x45 in Story, use same logic in Visual Lab.
HUD: counts like artist: lanterns 7, glints 220/6, letters 4,815, stars 187, cars 14, fps.
Learn panel: formulas per scene.
Techniques learned from @dwcminh.ascii lakeside.py: Bezier, grain, smooth() easing, sparkles count, butterfly sin+sin, halftone dots, counts, code-on-screen. Scenes are original, NOT copies.

## 5. FILE 3 - STORY MODE
Title: "Dual Blades: A Story in Six Chapters"
Story: You are WAVELORD. Two blades - Summer sun (gold #ffd23f) + Winter ice (ice blue #8fe8ff). Lost second blade, travel 6 scenes.
Characters: PIXEL SPRITES - keep them. Do NOT convert to Bezier/polygons.
- WAVELORD: pixel sprite, dark hair, dark jacket, dual blades crossed on back, 2 eyes. Stands left.
- WILLOW: pixel sprite, green leaf dress, face 2 dots + smile, hair flowing green, green glow. Sits on stone arch in Ch1, NOT swing.
- RIVAL: pixel sprite, neon jacket magenta outline, cyan hair, smirk, hand on blade, outline brightness 0.7 + 0.3*sin(t*8).
Swords: PIXEL SPRITES - stepped diagonal pixels, NOT smooth polygons. Gold + glow #ffaa00, Ice + glow #00FFFF.
Chapters:
1. Mirror Lagoon Summer - Willow on arch. Willow: "Your blade is glowing. Why?" You: "It started at the lagoon..." Willow: "Then follow the lanterns. When they turn orange, you'll know you're close." Choice: [Ask about arch] / [Ask about lagoon]. Music: story_summer (95 BPM, k=5, triangle, lullaby).
2. Mountain Autumn - 29 leaves. Narration: "The lanterns turned orange..." Choice: [Climb faster] / [Rest and watch sunset] -> "Sometimes the maths needs a pause." Music: story_autumn (80 BPM, k=8, minor).
3. City Rain Night - Rival. Rival: "You're still looking for it?..." You: "It wants to be together..." Rival: "Then prove it. Or walk away." Choice: [Fight] / [Talk] - Fight = tense 10s (BPM 120, k=30), Talk = map. Remembered in Ch4. Music: story_city (70 BPM, k=2, lo-fi FM, rain = filtered noise).
4. Mirror Lagoon Winter - Frozen, ice blade in lagoon ice. If Fought: "Your arms still ache..." Choice: [Melt the ice] / [Freeze the sun] - Melt = 5s blend Winter->Spring, glints 6->126, music 60->95 BPM, "Sun + Ice. Two blades. One wavelord." Freeze = stays Winter, sparse bell, "Some maths stays cold..." Music: story_winter (60 BPM, k=3, one bell).
5. Desert Dunes - "The map said the desert would be empty. It lied. The dunes were singing." Choice: [Follow the singing] / [Rest at oasis]. Music: story_desert (90 BPM, k=10, FM sitar, wind).
6. Aurora Forest Finale - All 3 together. Willow: "You found it. Both of them." Rival: "Don't waste it..." You: "It's not about the blades. It's about the maths..." Final Choice: [Keep both blades] / [Give Summer to Willow] / [Give Winter to Rival] - 3 endings. "Math is Music. Math is Art. - Wavelord" Music: story_aurora (75 BPM, k=4, bells + choir pad).
Tech: Full-screen, letterbox bars, dialogue box bottom glassmorphism, typewriter 30ms/letter, click to continue, chapter title cards fade 2s, camera pan sin(t*0.1)*5.
Pixel 160x90 on phone. ASCII grid 107x45 (4,815 cells).
Test: Pixel 31 fps, Halftone 31 fps, ASCII 14-15 fps (needs fix below).

## 6. FINAL COMBINED APP
Landing: Title "Wavelord Math Lab - Math is Music. Math is Art." Subtitle "Everything here is made from maths. No AI images. No MP3s. Just functions."
3 doors with live previews:
- Music Lab: live waveform, idle animated sine when no audio (NOT flat line)
- Visual Lab: live mini Mirror Lagoon preview
- Story Mode: "Chapter 1: Dual Blades, Four Seasons" thumbnail
Footer: "Built for Wavelord Math Lab - Techniques learned from @thel.ab67 reel + @dwcminh.ascii lakeside.py - Scenes are original Wavelord compositions. Sources: Fourier + Chowning + Xenakis"
Nav: Bottom, safe-area padding, never overlaps title.
Deliver: ONE ZIP: `/wavelord-math-lab-final/` with `wavelord-math-lab-final.html` (ONE file, already combined, opens directly, NO picker, NO Save button, NO build.html, NO srcdoc iframes) + `PROJECT-DOCS.md`
If ZIP too big, deliver single HTML file directly.

## 7. WHAT TO IMPROVE (do in combine)
- ASCII FPS: 14-15 fps -> target 25+ fps. Fix: use 80x34 grid (2,720 cells, DOWN from 107x45 = 4,815 cells). Do NOT use 100x50 (5,000 cells, MORE). Also: draw every 2nd frame on mobile, cache static background letters, only redraw moving parts.
- HQ Screenshot: ADD button [HQ Screenshot] in Story + Visual Lab. When tapped: pause t, render ONE frame at 4x res (1280x720, Pixel 2px, grain 0.12, bloom 3-pass, vignette, contrast 1.25x, saturation 1.3x), show full-screen 3s with "HQ - Screenshot Now" + [Resume]. Live mode stays fast, HQ is for posting.
- Music Toggle: ADD in Story Mode - mute / unmute music, icon 🔊 / 🔇, top-right, safe-area.
- Back to Lab: ADD button in Story Mode - bottom nav, returns to Landing, stops music.
- Colour grading (live): contrast 1.15x, saturation 1.2x, true blacks #000000, vignette 15%. HQ: contrast 1.25x, saturation 1.3x, vignette 20%.
- Grain: Live 0.08 opacity every 3rd frame. HQ 0.12.
- Glow / Bloom: Bright objects (lantern, sword, neon, moon) = 3-pass: large 0.15 opacity radius 20px, medium 0.3 radius 8px, core 1.0.
- Density: VISUAL LAB ONLY. Do NOT change Story layouts. In Visual Lab: fill empty sky/water: 80 stars, 3 clouds fBm, 3 birds sin flap, water ripple lines every 4px sin shift, 50 micro-glint pixels.
- Mirror Lagoon FPS: Must stay 25+ fps. Low-res offscreen + reflection only for arch+lanterns+pillars.
- Spring blend: 5s, glints 6->126, music 60->95 BPM.
- Neon flicker: City signs flicker on kick.
- Rival scale: Same height as Wavelord. Willow scale in Finale: 2x, same as Ch1.

## 8. WHAT NOT TO DO
- Do NOT keep Lakeside tree + swing + lake. REMOVED.
- Do NOT use build.html + picker + Save button. Do NOT use srcdoc iframes. Direct merge only.
- Do NOT rebuild Audio / Visual / Story from scratch. Use attached files + allowed edits in Corrections.
- Do NOT change story, dialogue, chapters, music modes, Story layouts. Only combine + Section 7 fixes.
- Do NOT make live mode heavier to chase HQ. Live = playable, HQ = postable.
- Do NOT mark Status as Working. Status = Untested until I test on my phone.

## 9. PROJECT-DOCS.md - CODEX (14 sections)
1. What Is It? 2. Features 3. How It Works 4. The Buddy (No Buddy - web app) 5. The AI Brain (No AI in app. Claude wrote code, Gemini combined) 6. Tech Stack (HTML, JS, Canvas 2D, Web Audio) 7. Key Files 8. Bugs + Fixes (MENU overlap, Halftone 2-8fps, ASCII 14fps, City 13fps, Lagoon 9fps, Save blocked in SuperCode, Rival boxy, Sword line, Willow tiny, ASCII grid fix 80x34) 9. TODO 10. Secrets / Value (Techniques: Bezier, grain, smooth(), sparkles, butterfly sin+sin, halftone dots, counts, code-on-screen. Reuse: low-res offscreen + smoothing false. How to add chapter: copy Ch1, change scene + dialogue + music) 11. Status: Untested 12. Links: [[Wavelord-Math-Lab-Audio]], [[Wavelord-Math-Lab-Visual]], [[Tech Stack - My Brain]] 13. Skills Learned 14. Combine Notes

## 10. TEST CHECKLIST (for Gemini to state, NOT to mark as passed)
- Landing -> 3 doors open, no MENU overlap
- Music Lab -> play, Draw-To-Play, sliders (BPM, k, cutoff, volume, swing), Share
- Visual Lab -> 8 scenes (NO Lakeside, Underwater NEW works), Pixel default, Pixel/Halftone/Ascii/Math toggle, HUD counts, Learn panel
- Story Mode -> Play all 6 chapters, Fight vs Talk, Melt vs Freeze, 3 Finale endings, HQ Screenshot, Music Toggle, Back to Lab, FPS (Pixel 25+, ASCII 25+ after 80x34 fix)
- Phone: Android Chrome, touch, safe-area

Final message from Gemini: "Combined. Test Landing -> Music -> Visual -> Story. Say NEXT if you want more."