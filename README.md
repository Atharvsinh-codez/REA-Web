<div align="center">

# REA-Website

**Reverse engineer any website. Paste a URL, get the same site back as real code.**

An agent skill that captures a live page with Context.dev, rebuilds it with the `design-to-code` skill,
and compares the result side by side with the original until the two match.

[![License: MIT](https://img.shields.io/badge/license-MIT-2563eb?style=flat-square)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/agent-skill-f97316?style=flat-square)](skills/reverse-engineer-website/SKILL.md)
[![Default stack](https://img.shields.io/badge/default-Next.js-000000?style=flat-square&logo=nextdotjs)](skills/reverse-engineer-website/references/build-stack.md)
[![Capture](https://img.shields.io/badge/capture-Context.dev-1d4ed8?style=flat-square)](https://www.context.dev)

</div>

## What it does

You connect this skill to your coding agent and send it a link:

> Reverse engineer https://example.com

The agent then:

1. Asks which stack you want. **Next.js is the recommended default.** Vite + React or any other stack works too.
2. Asks for your [Context.dev](https://www.context.dev) API key, once, and stores it in a git-ignored file.
3. Captures the page through Context.dev: a high-quality **full-page screenshot from hero to footer** on desktop and mobile, plus the page copy, every image, and the metadata.
4. Rebuilds the page as real, responsive, semantic code with the [`design-to-code`](skills/design-to-code/SKILL.md) skill. No screenshot pasted behind the page.
5. Screenshots its own build, puts it **side by side with the original**, and measures the difference tile by tile.
6. Fixes what does not match and compares again, at least twice per viewport.
7. Hands you the project with an honest readiness verdict and the comparison images as evidence.

## How it works

```mermaid
flowchart LR
    A[User pastes URL] --> B[Agent asks for stack<br/>and Context.dev key]
    B --> C[capture.mjs<br/>Context.dev full-page capture]
    C --> D[slice.mjs<br/>agent inspects every tile]
    D --> E[design-to-code<br/>build in Next.js or chosen stack]
    E --> F[snapshot.mjs<br/>screenshot the build]
    F --> G[compare.mjs<br/>side by side + pixel diff]
    G -->|differences| H[Fix root causes]
    H --> F
    G -->|matches| I[Hand over the project]
```

## Requirements

- A coding agent that supports skills (Factory Droid, Claude Code, Codex, Cursor, and similar).
- Node.js 20 or newer.
- Google Chrome, Microsoft Edge, or Chromium on the machine, for screenshots of the build. If none is installed: `npx playwright-core install chromium`.
- A Context.dev API key. Create a free one at [context.dev/signup](https://www.context.dev/signup). Screenshots do not work without a key.

## Install

Both skills in this repository are needed: `reverse-engineer-website` drives the workflow and `design-to-code` does the build.

```bash
npx skills add https://github.com/Atharvsinh-codez/REA-Website
```

<details>
<summary><b>Manual install</b></summary>

Clone the repository and copy both skill folders into your agent's skills directory. Keep them side by side.

| Agent | Personal | Per project |
|---|---|---|
| Factory Droid | `~/.factory/skills/` | `<repo>/.factory/skills/` |
| Claude Code | `~/.claude/skills/` | `<repo>/.claude/skills/` |
| Codex | `~/.codex/skills/` | `<repo>/.codex/skills/` |

```bash
git clone https://github.com/Atharvsinh-codez/REA-Website.git
mkdir -p ~/.factory/skills
cp -r REA-Website/skills/reverse-engineer-website REA-Website/skills/design-to-code ~/.factory/skills/
```

</details>

Then install the script dependencies once:

```bash
npm install --prefix ~/.factory/skills/reverse-engineer-website/scripts
```

The agent runs this itself if you skip it.

## Use it

Open your agent in an empty folder, or in the project where the page should live, and say:

```text
Reverse engineer https://example.com
```

Other prompts that trigger the skill: "clone this website", "rebuild this URL in Next.js", "make the same website as this link".

When the agent asks for the Context.dev key, paste it in the chat, or set it yourself first:

```bash
export CONTEXT_DEV_API_KEY="your-key"
```

The agent saves a pasted key to `.rea/.env`, which is git-ignored. It does not print the key, pass it on a command line, or copy it into the generated site.

## File structure

```text
REA-Website/
├── README.md
├── LICENSE
└── skills/
    ├── reverse-engineer-website/        the skill you invoke
    │   ├── SKILL.md                     the workflow the agent follows
    │   ├── agents/
    │   │   └── openai.yaml              display name and default prompt
    │   ├── references/
    │   │   ├── context-dev.md           capture options, output, failures, limits
    │   │   ├── build-stack.md           Next.js (recommended), Vite, other stacks
    │   │   └── comparison-loop.md       how to read the diff and what to fix first
    │   └── scripts/
    │       ├── capture.mjs              Context.dev full-page capture
    │       ├── slice.mjs                cut a tall screenshot into readable tiles
    │       ├── snapshot.mjs             screenshot the local build
    │       ├── compare.mjs              side-by-side images, pixel diff, report
    │       ├── lib/                     shared helpers
    │       └── package.json
    └── design-to-code/                  the build skill, used in step 4
        ├── SKILL.md
        ├── agents/
        └── references/
```

During a run the agent keeps its working files in `.rea/` at the root of your project:

```text
.rea/
├── .env                     your Context.dev key (git-ignored)
├── reference/               the original site
│   ├── desktop.png          full page at 1440x900
│   ├── mobile.png           full page at 390x844
│   ├── desktop-tiles/       viewport-sized slices plus overview.png
│   ├── page.md              the page copy
│   ├── page.html            rendered DOM, used as evidence only
│   ├── images.json          every image on the page
│   ├── assets/              the downloaded images
│   ├── metadata.json        title, description, Open Graph
│   └── manifest.json        viewports, sizes, warnings, credits used
├── build/                   screenshots of your new site
└── compare/                 side-by-side tiles, diff heatmaps, report.json
```

## The scripts

You can run every script by hand. Each one prints `--help`.

| Script | What it does | Example |
|---|---|---|
| `capture.mjs` | Full-page screenshots per viewport, copy, HTML, images, metadata, through Context.dev | `node capture.mjs https://example.com` |
| `slice.mjs` | Cuts a full-page screenshot into overlapping 900px tiles and an overview | `node slice.mjs .rea/reference/desktop.png` |
| `snapshot.mjs` | Full-page screenshots of the running build at the same viewports | `node snapshot.mjs http://localhost:3000` |
| `compare.mjs` | Reference next to build for every tile, a diff heatmap, and a ranked report | `node compare.mjs .rea/reference/desktop.png .rea/build/desktop.png` |

Example output from `compare.mjs`:

```text
Reference 1440x8451  Build 1440x7151
Height delta: -1300px (build minus reference)
Overall mismatch: 21.8%

Tile  y-range          mismatch
   1  0-900             21.93%
   2  900-1800           0.00%
   ...
Start with tile 1: it is the first one that diverges, and a height error there shifts everything below it.
```

Useful capture options:

| Option | Use it when |
|---|---|
| `--viewports desktop,tablet,mobile` | You also want a tablet reference |
| `--scroll` | Sections are blank because the site lazy-loads on scroll. Needs a paid Context.dev plan |
| `--wait-for 5000` | The page is slow to render |
| `--theme dark` | You want the dark version |
| `--country us` | The site blocks or redirects by region |

The full list is in [context-dev.md](skills/reverse-engineer-website/references/context-dev.md).

## Limits

- **One URL is one page.** For a multi-page site, give the agent each URL. It adds them as routes in the same project.
- **Public pages only.** Pages behind a login, paywall, or bot challenge are out of scope, and the skill will not try to get around them.
- **Page height.** Context.dev caps a screenshot at 40 megapixels, about 27,000px of page at 1440px wide.
- **Lazy content.** Without `--scroll`, sections that only load while scrolling can come back blank.
- **Dynamic content.** Carousels, videos, and live counters are captured in one state.
- **Fonts.** Commercial fonts are not copied from the original site. The agent uses a licensed or open equivalent and reports the substitution.
- **Behavior.** The skill reproduces what the page looks like. Back ends, forms, and logged-in features are not recreated.
- **Your responsibility.** Only clone sites whose brand, copy, and images you have the right to reuse.

## Credits

- [`design-to-code`](https://github.com/Atharvsinh-codez/skills) by Atharv Jadav. The copy in `skills/design-to-code/` is taken from commit `8148865` of that repository, unmodified, under its MIT license.
- [Context.dev](https://www.context.dev) for the capture API.

## License

[MIT](LICENSE)
