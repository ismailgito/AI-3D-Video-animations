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

<div align="center">

![Multi-Agent Setup: AGENTS.md + Skills](assets/agents-install.gif)

</div>

| Agent / Tool | Rules Entrypoint | Skills Discovery |
|---|---|---|
| **Hermes / OpenClaw / Codex / OpenCode / Cursor / Windsurf** | [`AGENTS.md`](AGENTS.md) | [`.agents/skills/`](.agents/skills/) |
| **Antigravity / Gemini CLI** | [`AGENTS.md`](AGENTS.md) · [`GEMINI.md`](GEMINI.md) | [`.agents/skills/`](.agents/skills/) |
| **Claude Code** | [`CLAUDE.md`](CLAUDE.md) (imports `@AGENTS.md`) | [`.claude/skills/`](.claude/skills/) (junction → `.agents/skills/`) |

### Agent Installation & Setup Prompts

Copy and paste the matching prompt into your coding agent on first run to verify requirements, link skills, and initialize the workspace:

#### Universal Bootstrap Prompt (Any Coding Agent)

```text
Read AGENTS.md and check this workspace environment for the 3D Shorts pipeline:
1. Verify Node.js, Python, ffmpeg, ffprobe, and headless browser tooling (Playwright or agent-browser) are installed.
2. Verify all 15 skills exist in .agents/skills/ (shot-director, shot-testing, and threejs-*).
3. Verify styles/sample-video.md, Logos/, and references/ are readable.
Report any missing tool or skill and wait for my next instruction.
```

#### Hermes Agent

```text
Read AGENTS.md and load the project skills from .agents/skills/ (shot-director, shot-testing, and threejs-*).
If you also check global skills in ~/.hermes/skills/, keep .agents/skills/ as this repo's source of truth,
verify ffmpeg, Python, and Playwright/Chromium are callable from shell, and confirm you are ready to build 1080x1920 30fps Three.js shorts.
```

#### OpenClaw

```text
Load workspace rules from AGENTS.md and project skills from .agents/skills/ (highest project precedence).
Verify that Python HTTP serving, headless browser automation, and ffmpeg/ffprobe are available in this workspace,
and confirm readiness to run the references -> styles -> scripts -> shots -> output/ pipeline.
```

#### Antigravity & Gemini CLI

```text
Read AGENTS.md and GEMINI.md, and confirm discovery of all 15 skills in .agents/skills/.
Verify Node.js, Python, ffmpeg, ffprobe, and headless browser verification tools are working,
then summarize the current episode status in scripts/, shots/, and output/.
```

#### Claude Code

```text
Read CLAUDE.md (which imports AGENTS.md) and confirm .claude/skills/ resolves all 15 skills from .agents/skills/.
If .claude/skills/ is missing or broken after cloning on a new machine, recreate the link/mirror from .agents/skills/
(Windows junction or POSIX symlink), verify ffmpeg and headless browser tooling, and confirm readiness.
```

#### Codex CLI / OpenCode / Cursor / Windsurf / Copilot

```text
Read AGENTS.md as the single source of truth and use .agents/skills/*/SKILL.md for directing, Three.js scenes, and shot testing.
Verify local HTTP serving, headless browser checks (1080x1920), and ffmpeg/ffprobe work on this machine,
then confirm you are ready to execute the 3D Shorts pipeline.
```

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
│   ├── agents-install.gif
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

---

## Usable Prompts (Copy & Paste into Any Coding Agent)

These prompts follow `AGENTS.md` and `.agents/skills/`, so they work identically in **Hermes, OpenClaw, Antigravity, Claude Code, Codex CLI, Gemini CLI, OpenCode, Cursor**, and other coding agents.

### 1. Analyze a New Reference Video (`references/` → `styles/`)

```text
Read AGENTS.md first. Analyze the reference video at references/<folder>/<video>.mp4
(using rea-video if available, or ffmpeg frame extraction) and write a visual, camera,
lighting, pacing, and 9:16 adaptation spec to styles/<style-name>.md following the
same structure as styles/sample-video.md.
```

### 2. Plan an Episode Script & Shot List (`scripts/`)

```text
Read AGENTS.md, styles/sample-video.md, and .agents/skills/shot-director/SKILL.md.
Create an episode script, beat sheet, and 1080x1920 30fps shot list for "<EPISODE TOPIC>"
and save it to scripts/ep1.md. Target ~20 seconds (5-7 shots), respect 9:16 safe zones,
front-load motion in the first 0.5s of each shot, and use logos from Logos/ where relevant.
```

### 3. Build the Shared Character Rig (`shots/`) (OPTIONAL)

```text
Read AGENTS.md, styles/sample-video.md, and .agents/skills/threejs-materials/SKILL.md.
Create a reusable Three.js character bust + orange disc rig module in shots/shared/characterRig.js
that matches styles/sample-video.md (desaturated/monochrome toon-shaded bust overlapping
an emissive #F99611 orange disc, subtle scale/drift idle motion, and clean dispose()).
```

### 4. Build a Single Three.js Shot (`shots/ep1/`)

```text
Read AGENTS.md, styles/sample-video.md, scripts/ep1.md, and the relevant threejs-* skills
in .agents/skills/. Build Shot <N> as a self-contained 1080x1920, 30fps Three.js scene in
shots/ep1/shot-0<N>.html using the shared rig in shots/shared/characterRig.js.
Expose window.__setTime(t) (and support ?t=<seconds>&paused=1) for deterministic rendering,
and ensure frame 0 is a composed non-black poster frame.
```

### 5. Test, Render Frames & Export MP4 (`output/ep1/`)

```text
Read AGENTS.md and .agents/skills/shot-testing/SKILL.md.
Serve the workspace over local HTTP, open every shot in shots/ep1/ in a 1080x1920 headless
browser, and assert zero console/page/WebGL errors and non-blank poster frames.
Capture 30fps PNG sequences into output/ep1/frames/, encode per-shot MP4s and
output/ep1/final.mp4 with ffmpeg, and verify 1080x1920 @ 30fps using ffprobe.
```

### 6. End-to-End Episode Prompt (Idea → Verified `final.mp4`)

```text
Read AGENTS.md, styles/sample-video.md, and the required skills in .agents/skills/.
Produce Episode 1 ("<TOPIC OR HOOK>") end-to-end:
1. Write the beat sheet and shot list in scripts/ep1.md (using shot-director).
2. Build a shared character rig in shots/shared/ and one 1080x1920 30fps Three.js scene
   per shot in shots/ep1/ with deterministic window.__setTime(t) support and Logos/ badges.
3. Verify all shots in a headless browser, inspect keyframe screenshots against
   styles/sample-video.md, and render + concatenate output/ep1/final.mp4 via ffmpeg.
```

---

## Alternatives

Prefer a ready-made option over building scenes with a coding agent? Check out:

| Alternative | Link | Best for |
|---|---|---|
| **Nafay3D** | [nafay3d.com](https://nafay3d.com) | Ready-made 3D visuals and styles, no pipeline setup |

> This repo is for fully custom, deterministic, agent-built `1080×1920` Three.js shorts. Use the alternative above for quicker, template-style results.
