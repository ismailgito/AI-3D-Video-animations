# Style: sample-video

Source: `references/sample-video/sample-video.mp4`, analysed with rea-video.
Source specs: 1280x720 (16:9), 30 fps, 21.2 s, 7 shots, 6 cuts, AAC audio.

**Read this first**
- The reference is a **2D motion-graphics self-intro** (a "motion designer / video editor" reel), not a 3D piece.
  It has flat vector shapes, UI mockups, a neon logo burst and **one real black-and-white photo** of a person cut out in a circle.
  There is no 3D character, no real camera and no real lighting rig. The sections below say **Observed** (measured or seen)
  and **Three.js translation** (my recommendation for this project) separately.
- The project target is **9:16, 1080x1920, 30 fps**. The source is landscape, so it must be re-composed, not cropped (see the 9:16 section).
- Colours marked *measured* come from pixel sampling of real frames (k-means plus saturated-pixel medians), not eyeballed.

---

## 1. Palette (hex)

### Background and neutrals (measured)
| Role | Hex | Where |
|---|---|---|
| Page white-pink (dominant, ~45-65% of frames in shots 2-6) | `#FDF0FA` | Main background of shots 2-6 |
| Page pink shadow / gradient edge | `#F6E0E0` | Soft vignette and swoosh behind the portrait |
| Warm skin-shadow neutral | `#DFC6B1` | Portrait midtones |
| Charcoal text / jersey | `#3A3632` | Body text, jersey |
| Mid grey (portrait) | `#726D69` | Portrait greys |

### Intro / outro gradient field (measured)
| Role | Hex |
|---|---|
| Lavender light | `#D6D0F7` |
| Lavender mid | `#B8B6F3` |
| Periwinkle | `#8B88C2` |
| Violet | `#6148B6` |
| Deep violet-blue | `#5B59B9` |
| Saturated blue accent (top-left bloom, shot 1) | `#1455B7` |
| Violet-magenta glow | `#C372FA` |

### Accent: orange (the brand colour, measured)
| Role | Hex |
|---|---|
| Orange core (circle, name, pills) | `#F99611` |
| Orange saturated peak | `#FE8700` |
| Orange text "Ferdus" | `#F78707` |
| Glow falloff | `#F8DCCD` (blends into page) |

### Neon burst, shot 7 (measured, median of saturated pixels)
| Blade | Hex |
|---|---|
| Cyan | `#31FBFC` |
| Yellow | `#E9E842` |
| Green | `#5EE334` |
| Magenta | `#CC5EE2` |
| Button core (dark violet-navy) | `#2A1B48` |

### Device UI (measured)
| Role | Hex |
|---|---|
| Phone / UI near-black navy | `#050D27` |
| Tablet screen teal-navy | `#18353F`, `#385A89` |
| Screen highlight | `#6B89A7`, `#A9BBC1` |

**Ratio to follow:** ~60% near-white pink or lavender field, ~10% orange accent, ~10-25% dark neutral or navy (type, devices),
neon colours only in the final burst. Orange appears only on interactive or identity elements (circle, name, pills, badges).

---

## 2. Character design

### Observed
- **One character**, shown as a **bust (head and shoulders)**, front-facing, looking straight at camera, neutral to slightly serious expression.
- Rendered as a **desaturated (black-and-white) photographic cutout**: a young man, short dark hair, dark crew-neck jersey with a white chest print.
- Framed inside a **perfect circle** filled with an orange gradient (`#FE8700` to `#F99611`) with a soft outer orange glow.
  The shoulders and the print break slightly past the circle's bottom edge, so the figure sits in front of the circle.
- Size: the circle is roughly 65-70% of frame height in shots 3-4 (approximate, from contact sheets).
- Motion: the figure never walks or gestures. It **pops in from a tiny dot** (scale-up with overshoot), then **scales and drifts slowly**.
  Secondary elements (sticker badges) fly in around it.
- Alongside the figure: a serif headline "Hi, I am **Ferdus**" (light serif, name in orange), a small-caps subtitle
  ("MOTION DESIGNER | VIDEO EDITOR"), a grey pill tag above, and an orange pill CTA below.

### Three.js translation (recommendation, since the project needs a repeatable rig)
- Keep the **same character rig in every shot** (project rule): one bust or full-body rig, fixed proportions, fixed palette.
- Match the look with a **flat or toon-shaded, desaturated figure** (grey ramp, `MeshToonMaterial` or unlit with a 3-step ramp)
  in front of an **orange disc** (`#F99611` core, emissive and bloom for the glow). Colour on the figure itself stays neutral so the orange pops.
- Keep the **circle-and-bust composition** as the signature frame: head at upper-centre of the disc, shoulders overlapping the disc edge.
- Idle motion should stay subtle (slow scale 1.0 to ~1.08 and a few pixels of drift), not walk cycles.

---

## 3. Camera moves

### Observed
There is **no real camera**. Everything is 2D layer animation. In camera terms:

| Time (s) | Move | Notes |
|---|---|---|
| 0.0-1.8 | Static frame, background gradient breathes | Title text fades or types in; a white dot grows from lower-centre |
| 1.73-2.13 | **Zoom-through transition** (0.40 s) | The white circle grows until it fills the screen, then the pink-white page is revealed |
| 1.83-2.30 | **Pop-in** | Orange circle with portrait scales up from a point |
| 2.3-5.3 | **Push-in** on portrait with text building | Portrait grows to its full size; text builds word by word |
| 5.3-10.5 | **Slow drift and scale** on portrait | A few pixels of drift; stickers fly in and land |
| 10.6-11.0 | **Slide-out** (0.33 s) | The whole title layout slides off left |
| 10.8-13.4 | **Diagonal slide-in with rotation** | Tablet mockup enters from lower-left, settles level |
| 13.3-13.4 | **Slide-up** (0.17 s) | Phone mockup slides up over the tablet |
| 16.17-16.57 | **Wipe** (0.40 s) | Neon blade shape sweeps across, replacing the page |
| 16.4-21.2 | **Rotation and growth** of the burst, then fade to black | Blades spin and extend; fade from ~20.5 s to black at 21.2 s |

### Three.js translation
- Use an **orthographic or low-FOV perspective camera**, with moves expressed as **layer or object animation**, not a roaming camera.
- Move vocabulary to implement: `popIn` (scale 0 to 1.1 to 1, ease-out-back), `pushIn` (scale 1.0 to 1.1 over the shot),
  `slideOut` / `slideIn` (0.33 s, ease-in-out), `zoomThrough` (disc scales to fill frame), `wipeBurst`, `fadeToBlack`.
- Transition durations to reuse: **0.17 s, 0.33 s and 0.40 s**. Never longer than 0.4 s.

---

## 4. Lighting

### Observed
- **No cast lighting.** The look is **high-key and flat**: bright pink-white field, soft gradient vignettes, no hard shadows.
- Depth cues come from **soft drop shadows** under the device mockups and the **orange glow** around the portrait circle.
- Intro and outro use a **lavender-to-violet gradient field** that acts as ambient colour light, with a bright bloom at the centre.
- The neon burst is **self-luminous**, with bloom and colour fringes (cyan and magenta edges), and the page falls to black at the very end.
- The portrait is **flat grey**, with no coloured light spill from the orange disc.

### Three.js translation
- `AmbientLight` high (~0.9-1.0) plus one very soft `DirectionalLight` (low intensity, **no shadow map**, or very soft/blurred shadows).
- Fake the drop shadows with a blurred plane or sprite under devices, not real shadow maps.
- Glow and neon via **UnrealBloomPass** (or an emissive material plus bloom); the orange disc and neon blades are the only emissive objects.
- Background gradients as a full-screen quad or shader gradient (lavender to violet, `#D6D0F7` to `#5B59B9`), animated slowly.
- Tone mapping off or neutral, so the near-white `#FDF0FA` does not clip.

---

## 5. Pacing

### Observed (measured)
- Duration **21.2 s**, 7 shots, **6 cuts**, mean shot length **3.03 s**, about **17 cuts a minute**.
- Shot lengths: **1.8 / 0.5 / 3.0 / 5.5 / 2.6 / 3.0 / 4.8 s**.
- Cut times: 1.83, 2.30, 5.30, 10.80, 13.37, 16.37 s.

| # | Time | Length | Content |
|---|---|---|---|
| 1 | 0.00-1.83 | 1.8 s | Gradient intro, "LOOKING FOR A VIDEO EDITOR?", white circle grows |
| 2 | 1.83-2.30 | 0.5 s | Pink-white page, orange portrait circle pops in (bridge shot) |
| 3 | 2.30-5.30 | 3.0 s | Portrait full, "Hi, I am **Ferdus**" builds, pills appear |
| 4 | 5.30-10.80 | 5.5 s | Same layout, stickers and badges fly in (the longest hold) |
| 5 | 10.80-13.37 | 2.6 s | Tablet mockup + "Motion graphic" title, phone slides in |
| 6 | 13.37-16.37 | 3.0 s | Two phones ("Reels"), then neon wipe |
| 7 | 16.37-21.20 | 4.8 s | Neon burst around "Contact ME!" button, fade to black |

- **Structure:** hook question, identity, proof (work shown on devices), call to action. About 3 s per beat, with a short 0.5 s bridge shot.
- **Rhythm:** motion is front-loaded in every shot (elements arrive in the first ~0.5 s, then it holds).
  The change curve is busiest at 0-2 s, around 5 s, 11-14 s and 16-18 s.
- **Audio (inferred, unconfirmed):** the tool estimates music at about **95.7 BPM** (a beat every ~0.63 s) and likely stock-library music.
  I did not listen to the track, and I did not check whether cuts land on beats.

### Three.js translation
- Keep **one scene per shot** (project rule). Target 5-7 shots for a 20 s short, with shot lengths between 2.5 and 5.5 s and one very short bridge shot (~0.5 s).
- At 30 fps: 0.5 s = 15 frames, 3 s = 90 frames, a 0.33 s slide = 10 frames.

---

## 6. 9:16 adaptation (1080x1920)

The source is **16:9 landscape (1280x720)**, so a centre crop would cut the layout in half. Re-compose it instead:

- **Stack vertically:** headline on top, the circle-and-bust and devices in the middle, pills and CTA at the bottom.
  The source puts the portrait on the left and the text on the right. In 9:16, the text goes **above or below** the disc.
- **Scale up the hero:** the portrait disc can be about 80% of frame width (~860 px) in the portrait shots (my suggestion, not measured).
- **Safe area (general platform convention, not from the source):** keep key content inside roughly the central 1080x1400 band.
  Leave about the top 10% and bottom 20% free of text, because Shorts/Reels UI covers those areas.
- **Devices:** show **one phone large** in 9:16 (the source's two-phone layout will not fit). Keep the tablet shot as a single tilted device.
- **Neon burst:** keep it centred. It works in any aspect ratio, but scale the blades to extend past the top and bottom edges.
- **Type:** the source headline is a light serif at roughly 8-10% of frame height. In 9:16, keep it at ~5-6% of frame **height**
  (about 100-115 px), on two to three lines.
- Frame rate stays **30 fps** (matches the source).

---

## Caveats

- No VLM was configured, so shot classification beyond pixel statistics is **my reading of the frames**.
  The tool's per-shot guess of "3D render" is wrong for this video. It is flat 2D motion graphics (the tool's overall verdict, code/template render, agrees).
- OCR, packaging and stem separation **crashed (segfault)** in this environment, so all on-screen text was read by eye.
  Small text (pills, subtitle) may be slightly misread.
- Soundtrack, sound effects and beat alignment were **not auditioned**.
- The portrait is a **real photo** of a real person. Reuse the *style* (B&W cutout in an orange disc) but not the person's likeness.
  The reference's own text claims are not verified here.
