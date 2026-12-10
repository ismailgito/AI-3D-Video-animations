# 3D Shorts Project

Universal agent instructions for **all coding agents** (Hermes, OpenClaw, Antigravity, Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Windsurf, etc.).

## Core Rules

- **Style**: Always follow `styles/sample-video.md` (palette, typography, character bust-in-orange-disc framing, flat/high-key lighting, 9:16 vertical composition, and transition timings).
- **Format**: `1080x1920` (9:16), `30fps`, Three.js, **one scene per shot**.
- **Character Continuity**: Keep the **same character rig** in every shot (share a reusable character rig module across all scenes in an episode).
- **Flow**: `references/` → `styles/` → `scripts/` → `shots/` → `output/<episode>/` → verify & test (headless browser + FFmpeg).

## Project Structure

- `references/` — Source reference videos (e.g., `references/sample-video/sample-video.mp4`).
- `styles/` — Visual & pacing specs extracted from references (always follow `styles/sample-video.md`).
- `Logos/` — Brand/tool PNG & SVG assets for scenes and motion-graphic badges.
- `scripts/` — Episode scripts, beat sheets, and shot lists (video scripts, not build tools).
- `shots/` — Three.js shot scenes (one scene per shot) and shared scene/character rig modules.
- `output/` — Rendered frames and encoded MP4 clips per episode (e.g., `output/ep1/`).
- `.agents/skills/` — Canonical agent skills (`agentskills.io` format). Mirrored at `.claude/skills/` for Claude Code.

## Pipeline & Verification

1. **Analyze references** (`references/`): Inspect reference footage (via `rea-video` if installed, or `ffmpeg` frame extraction) and write/update specs in `styles/`.
2. **Plan shots** (`scripts/`): Use `.agents/skills/shot-director/SKILL.md` to produce a beat sheet and shot list aligned to `styles/sample-video.md`.
3. **Build scenes** (`shots/`): Implement each shot as a `1080x1920`, `30fps` Three.js scene using the shared character rig and relevant `.agents/skills/threejs-*/SKILL.md` guides. Expose a deterministic time hook (e.g., `window.__setTime(t)` or `?t=...`) when rendering frames.
4. **Render & verify** (`output/<episode>/`): Follow `.agents/skills/shot-testing/SKILL.md`:
   - Serve the workspace over a local HTTP server (never `file://`).
   - Use any available browser automation tool (Playwright, `agent-browser`, or your agent's built-in browser tool) at `1080x1920`.
   - Assert zero console/page/WebGL errors, non-blank frame 0 (poster frame), keyframe visual checks, and encode/validate `30fps` MP4s with `ffmpeg` / `ffprobe`.

## Available Skills (`.agents/skills/`)

Load the relevant `SKILL.md` before planning shots, writing Three.js code, or testing:

- `shot-director` — `.agents/skills/shot-director/SKILL.md` (camera moves, pacing, shot lists, review checklist)
- `shot-testing` — `.agents/skills/shot-testing/SKILL.md` (local HTTP verification, headless browser checks, 30fps frame capture & FFmpeg encoding)
- `threejs-fundamentals` — `.agents/skills/threejs-fundamentals/SKILL.md`
- `threejs-animation` — `.agents/skills/threejs-animation/SKILL.md`
- `threejs-materials` — `.agents/skills/threejs-materials/SKILL.md`
- `threejs-lighting` — `.agents/skills/threejs-lighting/SKILL.md`
- `threejs-geometry` — `.agents/skills/threejs-geometry/SKILL.md`
- `threejs-textures` — `.agents/skills/threejs-textures/SKILL.md`
- `threejs-loaders` — `.agents/skills/threejs-loaders/SKILL.md`
- `threejs-postprocessing` — `.agents/skills/threejs-postprocessing/SKILL.md`
- `threejs-shaders` — `.agents/skills/threejs-shaders/SKILL.md`
- `threejs-asset-pipeline` — `.agents/skills/threejs-asset-pipeline/SKILL.md`
- `threejs-performance` — `.agents/skills/threejs-performance/SKILL.md`
- `threejs-interaction` — `.agents/skills/threejs-interaction/SKILL.md`
- `threejs-react-three-fiber` — `.agents/skills/threejs-react-three-fiber/SKILL.md`
