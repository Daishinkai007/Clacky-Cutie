# Clacky Cutie — Satisfying Keyboard Key

An exploded-view mechanical switch gadget, modeled on a Blender-style render reference: tapered keycap floating above a stem with cross mount, a clear top housing, a metal spring, and a bottom housing tray with gold contact leaf and pins — all hovering in a vertical exploded stack.

## Design (v5, single soft keycap)
The exploded switch assembly was removed at the user's request — now just **one big chunky keycap** (SVG `viewBox 0 0 360 300`), modeled on a soft Blender-style macropad render: squat matte-pastel cap with huge rounded corners (same-color stroke 18), radial-gradient top face with dished inset and blurred sheen, gradient front/right skirts with ambient-occlusion strips, heart logo on the front skirt, cute face + pressed letter mapped onto the top plane. Sits on a soft radial ground shadow over the lavender page backdrop. Pressing dips the cap (CSS var press + inner translateY/scale) and tightens its shadow; face goes happy while pressed. The cap gently bobs (floaty on wrapper) and tilts with the cursor.

Polish pass (post-v5): corner stroke 22, saturated radial top, blurred rim light along the front corner edge + AO under the top-front edge, two-layer ground shadow (soft halo + blurred core), subtle feTurbulence matte grain clipped to the cap (opacity .05), studio vignette layer on the lavender backdrop, squishy press (scale 1.03/.94 + springy release), gentle rotate sway in floaty, hover brightness. Screenshots: `scratch/shots/polish-*.png`.

Earlier v4 soft-3D pass (kept for history):
- **Keycap** — radial-gradient top face (color keeps saturation, soft sheen ellipse blurred on top), vertical-gradient skirt with ambient-occlusion strip along its bottom edge, blurred edge highlights, fatter corner radius (stroke 13), soft cast-shadow ellipse under the floating cap.
- **Stem / spring** — soft linear gradients; cross socket blurred; spring gets a blurred highlight pass + soft contact shadow.
- **Clear top housing** — frosted gradients replace facet lines; big blurred specular streaks; AO strip at its bottom edge.
- **Bottom housing** — white tray gradients (barely tinted by switch color), pale grey-blue cavity with blurred inner shadow, softer gold.
- Ground shadow is now a radial-fade ellipse; page backdrop is a lavender gradient like the reference, and the desk mat was softened to matching lavender.
One isometric SVG assembly (`viewBox 0 0 340 610`) containing five part groups:
- **Keycap** — tapered slab (top face smaller than the flared base skirt), top/front/right faces with per-switch gradients, concave dish hint, glossy shine, cute face + pressed letter affine-mapped onto the top plane, heart logo on the front skirt.
- **Stem** — block with cross socket on top, colored per switch.
- **Clear top housing** — translucent frosted-glass tray with facet lines, shine, and stem hole.
- **Spring** — metallic zigzag coil with end rings; compresses on press.
- **Bottom housing** — rim + cavity tray with gold leaf, clip notches, and two gold pins hanging below.

Pressing animates the explosion into convergence: cap drops, stem slides toward the housing, clear housing lowers, spring compresses (scaleY .62, bottom-anchored), bottom housing rises slightly, shadow shrinks — then springs back. (Removed in v5.) Face goes happy (^‿^) while pressed. The whole stack gently bobs and tilts with the cursor.

Note: part motion uses CSS transitions on the SVG groups. In the agent harness's hidden/background iframe the document timeline freezes (currentTime stays 0), so transitions may appear stuck during automated evals — they animate normally when the page is actually visible.

## Sounds: 12 real recordings + 4 synthesized
Real press/release recordings (5 press variations randomized per hit, level-normalized by RMS/peak at load) live in `src/audio/real/{folder}-p0..p4.mp3` + `{folder}-r0.mp3`. From **KBSIM by tplai (github.com/tplai/kbsim), MIT License** — see `src/audio/CREDITS-kbsim.txt`.

Real: Kailh Cream, Cherry MX Blue, Topre 45g, Kailh Alpaca, Holy Panda, Gateron Ink Black, Kailh Box Navy, Cherry MX Brown, IBM Buckling Spring, SKCM Blue Alps, Gateron Ink Red, Cherry MX Black.
Synthesized (WebAudio recipes, also fallback if a recording fails): Boba U4 Silent, Cherry MX Silent Red, Membrane, Laptop Scissor.

Cards carry a "♪ REAL" / "SYNTH" badge; the now-playing panel shows which kind is playing.

## Extras
Physical keyboard presses the key and shows the letter on the cap; press counter + mash combo; speech-bubble milestones; every 100 clacks triggers a big animated celebration — per-letter pop-in gradient text ("Simply lovely!" at 100, "Absolutely adorable!" at 200, then Cuteness overload! / Pure magic! / Superstar clacker! / Unstoppably cute!, cycling) with a "N CLACKS ♡" subline, ~2.6s, plus a large particle burst; particles; filters (Clacky/Thocky/Creamy/Silent/Tactile/Clicky/Soft & Retro); volume, upstroke toggle, mobile vibration toggle, random-switch button.
