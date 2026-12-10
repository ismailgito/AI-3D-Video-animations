<div align="center">

![3D Shorts Studio — Pixel Art Banner](assets/hero-banner.gif)

# AI 3D Video Animations (`3D Shorts`)

**Universal, agent-agnostic Three.js pipeline for producing `1080×1920` (9:16), `30 fps` animated vertical shorts — ready for Hermes, OpenClaw, Antigravity, Claude Code, Codex CLI, Gemini CLI, OpenCode, Cursor, and Windsurf.**

</div>

---

## Overview

This repository is a structured workspace for turning reference videos, style specs, and brand logos into deterministic **Three.js 3D vertical shorts** (`1080×1920`, `30 fps`, one scene per shot) and verified MP4 outputs.

All agent instructions and skills follow open cross-agent standards (`AGENTS.md` + `.agents/skills/`), so any coding agent can read the rules, plan shots, write Three.js scenes, test them in a headless browser, and encode final video cuts with FFmpeg.

---

## Pipeline Flow

<div align="center">

![Pipeline Flow: Ref -> Style -> Script -> Shots -> MP4](assets/pipeline-flow.gif)

</div>

1. **`references/`** — Drop source reference footage (e.g., `references/sample-video/sample-video.mp4`) and analyze pacing, color, framing, and transitions (`rea-video` or `ffmpeg`).
2. **`styles/`** — Document the visual and motion specification (default: [`styles/sample-video.md`](styles/sample-video.md)).
3. **`scripts/`** — Write episode scripts, beat sheets, and shot lists using [`.agents/skills/shot-director/SKILL.md`](.agents/skills/shot-director/SKILL.md).
4. **`shots/`** — Build each shot as a self-contained `1080×1920`, `30 fps` Three.js scene sharing one consistent character rig across the episode.
5. **`output/<episode>/` & Verification** — Serve over local HTTP, verify runtime health and keyframes in a headless browser, capture frames, and encode `30 fps` MP4s via [`.agents/skills/shot-testing/SKILL.md`](.agents/skills/shot-testing/SKILL.md).

---

## Visual Style & Signature Composition

<table>
<tr>
<td width="280" align="center">

![Signature 9:16 Character Disc Sequence](assets/character-disc-demo.gif)

</td>
<td>

The project's visual baseline is defined in [`styles/sample-video.md`](styles/sample-video.md):

- **Format**: `1080×1920` (9:16 vertical), `30 fps`, one Three.js scene per shot.
- **Character Continuity**: Reuse the exact same desaturated/monochrome character bust rig inside the signature `#F99611` orange disc across every shot.
- **Palette**:
  - Page field: `#FDF0FA` (pink-white), `#F6E0E0` (soft vignette)
  - Intro/outro gradient: `#D6D0F7` → `#5B59B9` / `#2A1B48`
  - Brand accent: `#F99611` / `#FE8700` (disc, name, CTAs)
  - Dark UI & neutrals: `#050D27`, `#3A3632`, `#726D69`
  - Neon burst accents: `#31FBFC` (cyan), `#E9E842` (yellow), `#5EE334` (green), `#CC5EE2` (magenta)
- **Lighting**: Flat / high-key lighting (`AmbientLight` ~0.9–1.0, fake soft drop shadows, selective emissive bloom).
- **Motion & Transitions**: `popIn`, `pushIn`, `slideIn` / `slideOut`, `zoomThrough`, `wipeBurst`, `fadeToBlack` (`0.17 s`, `0.33 s`, `0.40 s`).

</td>
</tr>
</table>

---

## Multi-Agent Compatibility

| Agent / Tool | Rules Entrypoint | Skills Discovery |
|---|---|---|
| **Hermes / OpenClaw / Codex / OpenCode / Cursor / Windsurf** | [`AGENTS.md`](AGENTS.md) | [`.agents/skills/`](.agents/skills/) |
| **Antigravity / Gemini CLI** | [`AGENTS.md`](AGENTS.md) · [`GEMINI.md`](GEMINI.md) | [`.agents/skills/`](.agents/skills/) |
| **Claude Code** | [`CLAUDE.md`](CLAUDE.md) (imports `@AGENTS.md`) | [`.claude/skills/`](.claude/skills/) (junction → `.agents/skills/`) |

---

## Repository Structure

```text
AI-3D-Video-animations/
├── AGENTS.md                  # Canonical rules & workflow for all coding agents
├── CLAUDE.md                  # Thin entrypoint for Claude Code (@AGENTS.md)
├── GEMINI.md                  # Thin entrypoint for Gemini CLI / Antigravity
├── README.md                  # Project overview and documentation
├── assets/                    # Pixel-art animations used in documentation
│   ├── hero-banner.gif
│   ├── pipeline-flow.gif
│   └── character-disc-demo.gif
├── .agents/
│   └── skills/                # 15 cross-agent skills (shot-director, shot-testing, threejs-*)
├── .claude/
│   └── skills/                # Junction to .agents/skills/ for Claude Code
├── Logos/                     # Brand & tool PNG/SVG logos for scene badges
├── references/                # Reference videos (e.g., references/sample-video/)
├── styles/                    # Visual & pacing guides (styles/sample-video.md)
├── scripts/                   # Episode scripts, beat sheets, and shot lists
├── shots/                     # Three.js scenes (one scene per shot) & shared character rig
└── output/                    # Rendered frame sequences and final MP4s (e.g., output/ep1/)
```

---

## Included Skills (`.agents/skills/`)

| Category | Skills |
|---|---|
| **Directing & Testing** | `shot-director`, `shot-testing` |
| **Three.js Core** | `threejs-fundamentals`, `threejs-animation`, `threejs-geometry`, `threejs-materials`, `threejs-lighting` |
| **Textures, Shaders & FX** | `threejs-textures`, `threejs-loaders`, `threejs-shaders`, `threejs-postprocessing` |
| **Optimization & Ecosystem** | `threejs-asset-pipeline`, `threejs-performance`, `threejs-interaction`, `threejs-react-three-fiber` |

---

## Included Brand & Tool Logos (`Logos/`)

Ready-to-use PNG and SVG assets in [`Logos/`](Logos/) for motion-graphic badges and device mockups:

`Apify` · `Claude` · `Claude code` · `CSS` · `GA4` · `Gemini` · `Google ads` · `Google-Antigravity` · `GSC` · `Gsheets` · `GTM` · `HTML` · `Instagram` · `Javascript` · `Linkedin` · `Looker-studio` · `manus` (`.png` & `.svg`) · `mcp` · `Meta` · `n8n` · `Nextjs` · `Nodejs` · `Python`

---

## Quick Verification Workflow

1. **Serve locally** (required for ES modules and textures — never use `file://`):
   ```bash
   python -m http.server 4173
   ```
2. **Verify in a headless browser** at `1080×1920` (Playwright, `agent-browser`, or your agent's browser tool):
   - Confirm zero console, page, network, or WebGL errors.
   - Verify frame 0 is a composed poster frame (not blank/black).
   - Capture keyframes and deterministic `30 fps` PNG frames.
3. **Encode & inspect MP4 with FFmpeg**:
   ```bash
   ffmpeg -y -framerate 30 -i output/ep1/frames/shot-01/frame_%04d.png \
     -c:v libx264 -pix_fmt yuv420p -r 30 -movflags +faststart \
     output/ep1/shot-01.mp4
   ```
# AI-3D-Video-animations
