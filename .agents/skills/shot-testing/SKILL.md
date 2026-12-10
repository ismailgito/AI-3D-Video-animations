---
name: shot-testing
description: "Verify, screenshot, and render Three.js 1080x1920 30fps video shots in a headless browser and assemble MP4 outputs with FFmpeg. Use after building shots in shots/ or before delivering output/<episode>/."
---

# Shot Testing & Rendering

Tool-agnostic verification and rendering workflow for Three.js shots (`1080x1920`, `30 fps`). Works with Playwright (Node/Python), `agent-browser`, or any built-in browser automation tool.

## 1. Serve Over HTTP (Never `file://`)

ES modules, import maps, and local textures/logos (`Logos/`) fail under `file://`. Start a local static server at the project root:

```bash
python -m http.server 4173
# or: npx serve . -l 4173
```

## 2. Deterministic Scene Contract

Every shot scene (`shots/<ep>/shot-XX.html` or module) should support deterministic verification:
- Exact canvas size `1080x1920` (9:16 vertical), `devicePixelRatio = 1` for capture.
- Expose a deterministic time/frame hook on `window` when possible (e.g., `window.__setTime(seconds)` or `?t=<seconds>&paused=1`) so tests can inspect exact keyframes (`t=0`, midpoint, end) and capture jitter-free 30 fps PNG sequences (`dt = 1/30`).
- Never start on an empty/black frame at `t = 0` (frame 0 is the thumbnail/poster).

## 3. Browser & Runtime Checks

Open each shot at `http://localhost:4173/shots/...` in a headless browser (`1080x1920` viewport) using Playwright, `agent-browser`, or your agent's browser tool:

1. **Zero errors**: Assert zero `console.error`, zero `pageerror`, and no failed network requests (`status >= 400`) or WebGL shader compilation errors.
2. **Canvas & layout check**: Confirm `<canvas>` exists, renders non-zero dimensions (`1080x1920`), and is not blank/solid black at `t = 0`.
3. **Visual keyframe inspection**: Capture PNG screenshots at:
   - `t = 0` (poster frame)
   - Key animation transitions / midpoint
   - Final frame (before cut)
   Verify against `styles/sample-video.md` (palette, high-key background `#FDF0FA` or intro/outro gradient, `#F99611` orange accent, 9:16 safe zones keeping key text out of top 10% and bottom 20%, and consistent character rig across shots).

## 4. Frame Capture & MP4 Encoding (FFmpeg)

Render frame sequences at 30 fps into `output/<ep>/frames/shot-XX/` and encode with `ffmpeg`:

```bash
ffmpeg -y -framerate 30 -i output/ep1/frames/shot-01/frame_%04d.png \
  -c:v libx264 -pix_fmt yuv420p -r 30 -movflags +faststart \
  output/ep1/shot-01.mp4
```

Concatenate shot MP4s into the episode cut (`output/ep1/final.mp4`):

```bash
ffmpeg -y -f concat -safe 0 -i output/ep1/shots.txt \
  -c:v libx264 -pix_fmt yuv420p -r 30 -movflags +faststart \
  output/ep1/final.mp4
```

Validate final video metadata (`1080x1920`, `30/1` fps, non-zero duration):

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=width,height,r_frame_rate,duration \
  -of default=noprint_wrappers=1 output/ep1/final.mp4
```
