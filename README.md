# dan-skills

Skills shared by Dan for improving daily work efficiency with Claude Code.

## Prerequisites

- Node.js environment installed
- Ability to run `npx bun` commands

## Installation

### Quick Install (Recommended)

```bash
npx skills add dante-dan/dan-skills
```

### Register as Plugin Marketplace

Run the following command in Claude Code:

```bash
/plugin marketplace add dante-dan/dan-skills
```

### Install Skills

**Option 1: Via Browse UI**

1. Select **Browse and install plugins**
2. Select **dan-skills**
3. Select the plugin(s) you want to install
4. Select **Install now**

**Option 2: Direct Install**

```bash
# Claude Code Plugin Marketplace
/plugin install fe-deploy-setup@dan-skills

# Or via npx skills
npx skills add dante-dan/dan-skills --skill fe-deploy-setup
```

**Option 3: Ask the Agent**

Simply tell Claude Code:

> Please install Skills from github.com/Dante-dan/dan-skills

## Update Skills

To update skills to the latest version:

**Plugin Marketplace:**

1. Run `/plugin` in Claude Code
2. Switch to **Marketplaces** tab (use arrow keys or Tab)
3. Select **dan-skills**
4. Choose **Update marketplace**

You can also **Enable auto-update** to get the latest versions automatically.

**npx skills:**

```bash
npx skills update
```

## Available Skills

### create-minigame

WeChat minigame (with Web / Douyin / Xiaohongshu multi-platform support) full-stack architecture & cold-start growth template, distilled from 《视差之幕》 and 《绒豆工坊》:

- **Single-source UNIX architecture**: pure-function `src/core/`, isolated `src/platform.js`, `esbuild` (`es2017`) bundling, offline `wx-smoke.cjs` stub testing, optional code fortification, and WeChat DevTools CLI upload.
- **Share & Viral Loop System ([share-playbook.md](src/create-minigame/references/share-playbook.md))**:
  - **Deep-link level share cards**: `wx.shareAppMessage` with `lv=<index>` (or `mode=<m>&lv=<index>`) handled on both cold launch (`getLaunchOptionsSync`) and warm resume (`onShow`) so friends jump directly into that exact level.
  - **Group challenge copy & 5:4 covers**: group-challenge hooks (e.g. `「关名」本群第 3，来超我`), dynamic `onShareAppMessage` provider for top-right `···` menu, 500×400 cover cropping, and `withShareTicket: true` capture.
  - **Dual share channels & strict compliance**: `挑战群友` (`shareAppMessage`) + `晒图/朋友圈` (`showShareImageMenu({ needShowEntrance: true })`) with **zero forced/incentivized share gating** (微信运营规范 2.5.1).
  - **Group leaderboard upgrade path**: never show an empty friend leaderboard in standalone mode; step-by-step migration to `openDataContext` + `wx.getGroupCloudStorage` once 小程序备案 & networked mode are ready.
- **Retention, Analytics & Cold-Start Playbook**:
  - Victory-page **「添加到我的小程序」guide card** (`favGuide.js`) pointing to the top-right `···` capsule (levels 1–3, dismissible, max 3 shows).
  - Offline **We分析 (`wx.reportEvent`) funnel**: `game_enter → level_1_start → level_1_complete` + `share_action` / `share_open` / `fav_guide`.
  - **First-3-levels polish before New Game Seed**, **搜一搜** keyword/cover checklist, and **15s highlight video + non-ad social copy** pipeline.

Install directly:

```bash
npx skills add dante-dan/dan-skills --skill create-minigame
# Or via Claude Code Plugin Marketplace:
/plugin install create-minigame@dan-skills
```

### insta-cut / insta360-select / insta-edit

Three composable skills for the Insta360 workflow:

- [insta360-select](src/insta360-select/SKILL.md): review footage in Insta360 Studio, log coverage and events, compare evidence-backed stories, select shots by their contribution, and hand off source timecodes and high-quality ranges.
- [insta-edit](src/insta-edit/SKILL.md): creative Jianying editing, [editing recipes](src/insta-edit/references/techniques/index.md), adult animal avatars, sound, independent review, and highest-quality export. Works with selected shots or ordinary video, with hook/payoff checks and separate action, information, and emotional rhythm design.
- [insta-cut](src/insta-cut/SKILL.md): compose selection and editing, manage dated handoffs, private cloud backups checked once by unique filename, and user-approved local cleanup.

Install all three for the full workflow, or invoke either specialist on its own:

```bash
npx skills add dante-dan/dan-skills --skill insta-cut
npx skills add dante-dan/dan-skills --skill insta360-select
npx skills add dante-dan/dan-skills --skill insta-edit
```

### dan-watermark

Unified image watermark and output processing: add or remove X, WeChat, Xiaohongshu, and Douyin watermarks; clean EXIF/C2PA and invisible AI watermarks; compress, optimize, convert formats, and reduce image size.

Install directly:

```bash
npx skills add dante-dan/dan-skills --skill dan-watermark
```

### fe-deploy-setup

Auto-generates deployment infrastructure for **Nuxt 4 / Next.js** projects. One command to create a complete CI/CD + Docker deployment pipeline.

**Generated Files:**

| File | Purpose |
|------|---------|
| `.github/workflows/deploy.yml` | CI/CD: build → push Docker image to ghcr.io |
| `Dockerfile` | Production image (slim, non-root, build artifacts only) |
| `.dockerignore` | Docker build context exclusions |
| `deploys/docker-compose.prod.yml` | App + optional PostgreSQL orchestration |
| `deploys/deploy.sh` | VPS one-command deployment script |
| `deploys/.env.example` | Environment variable template |
| `deploys/ENV.md` | Environment variable documentation |

**Supported Frameworks:**

| Framework | Detection | Build Output |
|-----------|-----------|-------------|
| Nuxt 4 | `nuxt.config.ts` + `nuxt` in package.json | `.output/` |
| Next.js | `next.config.*` + `next` in package.json | `.next/standalone/` |

**Usage:**

Tell Claude Code any of these:

```
帮我生成部署配置
Set up deployment for this project
Generate CI/CD pipeline
```

The skill will automatically detect your project type, collect configuration through interactive questions, and generate all deployment files.

## Project Structure

```
dan-skills/
├── .claude/
│   └── skills -> ../src                  # Symlink for local dev / npx skills
├── .claude-plugin/
│   └── marketplace.json                  # Plugin Marketplace catalog
├── plugins/
│   └── fe-deploy-setup/
│       ├── .claude-plugin/
│       │   └── plugin.json               # Plugin manifest
│       └── skills/
│           └── fe-deploy-setup/
│               └── SKILL.md -> src/...   # Symlink to source
├── src/                                  # Skills source (canonical)
│   └── fe-deploy-setup/
│       ├── meta.json
│       └── SKILL.md
└── README.md
```

## License

MIT
