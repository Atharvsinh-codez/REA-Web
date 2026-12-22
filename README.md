<div align="center">

# REA-Web

[![Spark](https://spark.entire.vc/badges/atharvsinh-codez-rea-web/spark.svg?style=flat&theme=orange&metric=none)](https://spark.entire.vc/skills/atharvsinh-codez-rea-web?utm_source=github&utm_medium=readme&utm_campaign=badge&utm_content=flat-orange-none)

**Reverse engineer any website. Paste a URL, get the same site back as real code, with its animations and working interactive sections.**

A set of agent skills that capture a live page with Context.dev, rebuild it with the `design-to-code` skill,
compare the result side by side with the original until the two match, and then bring it to life.

[![License: MIT](https://img.shields.io/badge/license-MIT-2563eb?style=flat-square)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/agent-skills-f97316?style=flat-square)](skills/reverse-engineer-website/SKILL.md)
[![Default stack](https://img.shields.io/badge/default-Next.js-000000?style=flat-square&logo=nextdotjs)](skills/reverse-engineer-website/references/build-stack.md)
[![Capture](https://img.shields.io/badge/capture-Context.dev-1d4ed8?style=flat-square)](https://www.context.dev)

</div>

## What it does

You connect these skills to your coding agent and send it a link:

> Reverse engineer https://example.com

The agent then:

1. Asks which stack you want. **Next.js is the recommended default.** Vite + React or any other stack works too.
2. Asks for your [Context.dev](https://link.context.dev/athrix) API key, once, and stores it in a git-ignored file.
3. Captures the page through Context.dev: a high-quality **full-page screenshot from hero to footer** on desktop and mobile, plus the page copy, every image, and the metadata.
4. **Probes the original's motion and interaction**: what animates on load and on scroll, how buttons respond to hover and press, and which tabs, accordions, and carousels a visitor can operate.
5. Rebuilds the page as real, responsive, semantic code with the [`design-to-code`](skills/design-to-code/SKILL.md) skill. No screenshot pasted behind the page.
6. Screenshots its own build, puts it **side by side with the original**, and measures the difference tile by tile.
7. Fixes what does not match and compares again, at least twice per viewport.
8. **Brings it to life**: working showcases, animations, and micro-interactions, each checked against what the probe measured on the original.
9. Reviews the result and hands you the project with an honest readiness verdict and the comparison images as evidence.

## Result

A side-by-side comparison tile from a real run: the original site on the left, the rebuilt code on the right.

![Side-by-side comparison of the original site (left) and the build (right)](docs/showcase/comparison.jpeg)
## The skills

| Skill | What it is for | Works on its own |
|---|---|---|
| [`reverse-engineer-website`](skills/reverse-engineer-website/SKILL.md) | The workflow you invoke. Capture, probe, build, compare, fix, hand over | Needs `design-to-code` |
| [`design-to-code`](skills/design-to-code/SKILL.md) | Turns the reference into responsive, accessible code | Yes |
| [`micro-interactions`](skills/micro-interactions/SKILL.md) | Hover, press, focus, toggle, and copy feedback on every interactive element | Yes |
| [`web-animations`](skills/web-animations/SKILL.md) | Load entrances, scroll reveals, staggers, sticky headers, marquees, counters, loops | Yes |
| [`interactive-showcases`](skills/interactive-showcases/SKILL.md) | Tabs, accordions, carousels, pricing toggles, before/after sliders, product demos that actually work | Yes |

The last three also work outside a clone. Ask for them directly on any project:

```text
Add micro animations to the buttons and cards on this page
Add scroll animations to the landing page
Make the feature tabs and the testimonial slider work
```

When a reference site exists, they measure it and match it. When none exists, they use sensible defaults and stay restrained.

### design.how skills (included)

The nine open skills from [design.how](https://design.how) are included in this repository, so installing REA-Web installs them too. They are unmodified copies under their MIT license.

| Skill | What it does | Used by the clone workflow |
|---|---|---|
| [`ui-review`](skills/ui-review/SKILL.md) | Critiques a running build, accessibility included, and ranks what is broken | Yes, as the final review |
| [`make-font`](skills/make-font/SKILL.md) | Fits an open-licence font to the proportions of fonts you like. Never copies outlines | When no open font is close enough to the original's |
| [`token-mapping`](skills/token-mapping/SKILL.md) | Reports how hardcoded style values map onto your design tokens | On request, after the clone matches |
| [`build-design-system`](skills/build-design-system/SKILL.md) | Builds a design system from the UI an app already ships | On request, after handover |
| [`migrate-design-system`](skills/migrate-design-system/SKILL.md) | Moves screens onto an existing system's components | When cloning into a project that has a design system |
| [`component-docs`](skills/component-docs/SKILL.md) | Documents a component | On request |
| [`design-system-boss`](skills/design-system-boss/SKILL.md) | Routes vague whole-app design system requests to the others | No |
| [`make-logo`](skills/make-logo/SKILL.md) | Makes a logo | No |
| [`make-motion`](skills/make-motion/SKILL.md) | Makes a motion video with Remotion | No. Website animation is `web-animations` |

All nine also work on their own. Where each fits and how to refresh the copies: [design-how.md](skills/reverse-engineer-website/references/design-how.md).
## How it works

```mermaid
flowchart LR
    A[User pastes URL] --> B[Agent asks for stack<br/>and Context.dev key]
    B --> C[capture.mjs<br/>Context.dev full-page capture]
    C --> D[slice.mjs<br/>agent inspects every tile]
    D --> P[probe.mjs<br/>motion and widgets of the original]
    P --> E[design-to-code<br/>build in Next.js or chosen stack]
    E --> F[snapshot.mjs<br/>screenshot the build]
    F --> G[compare.mjs<br/>side by side + pixel diff]
    G -->|differences| H[Fix root causes]
    H --> F
    G -->|matches| L[Showcases, animations,<br/>micro-interactions]
    L --> Q[probe.mjs on the build<br/>compared with the original]
    Q -->|missing motion| L
    Q -->|matches| I[Review and hand over]
```

## Requirements

- A coding agent that supports skills (Factory Droid, Claude Code, Codex, Cursor, and similar).
- Node.js 20 or newer.
- Google Chrome, Microsoft Edge, or Chromium on the machine, for screenshots of the build and for the probe. If none is installed: `npx playwright-core install chromium`.
- A Context.dev API key. Sign up at <https://link.context.dev/athrix> to create a free key. Screenshots do not work without a key. The probe does not need a key.

## Install

Install all the skills (five of ours plus the nine from design.how) and keep them side by side. They refer to each other by relative path.

```bash
npx skills add https://github.com/Atharvsinh-codez/REA-Web
```

<details>
<summary><b>Manual install</b></summary>

Clone the repository and copy the skill folders into your agent's skills directory.

| Agent | Personal | Per project |
|---|---|---|
| Factory Droid | `~/.factory/skills/` | `<repo>/.factory/skills/` |
| Claude Code | `~/.claude/skills/` | `<repo>/.claude/skills/` |
| Codex | `~/.codex/skills/` | `<repo>/.codex/skills/` |

```bash
git clone https://github.com/Atharvsinh-codez/REA-Web.git
mkdir -p ~/.factory/skills
cp -r REA-Web/skills/* ~/.factory/skills/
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

Other prompts that trigger the skill: "clone this website", "rebuild this URL in Next.js", "make the same website as this link". Say "static copy only" if you do not want the animations and working widgets.

When the agent asks for the Context.dev key, paste it in the chat, or set it yourself first:

```bash
export CONTEXT_DEV_API_KEY="your-key"
```

The agent saves a pasted key to `.rea/.env`, which is git-ignored. It does not print the key, pass it on a command line, or copy it into the generated site.

## File structure

```text
REA-Web/
├── README.md
├── LICENSE
└── skills/
    ├── reverse-engineer-website/        the skill you invoke
    │   ├── SKILL.md                     the 10-step workflow the agent follows
    │   ├── agents/
    │   │   └── openai.yaml              display name and default prompt
    │   ├── references/
    │   │   ├── context-dev.md           capture options, output, failures, limits
    │   │   ├── build-stack.md           Next.js (recommended), Vite, other stacks
    │   │   ├── comparison-loop.md       how to read the diff and what to fix first
    │   │   └── design-how.md            where the design.how skills are used
    │   └── scripts/
    │       ├── capture.mjs              Context.dev full-page capture
    │       ├── slice.mjs                cut a tall screenshot into readable tiles
    │       ├── probe.mjs                record motion, hover states, and working widgets
    │       ├── snapshot.mjs             screenshot the local build
    │       ├── compare.mjs              side-by-side images, pixel diff, report
    │       ├── lib/                     shared helpers (API, images, browser launch)
    │       └── package.json
    ├── design-to-code/                  the build skill
    │   ├── SKILL.md
    │   ├── agents/
    │   └── references/
    ├── micro-interactions/              hover, press, focus feedback
    │   ├── SKILL.md
    │   ├── agents/
    │   └── references/recipes.md
    ├── web-animations/                  load, scroll, and looping animation
    │   ├── SKILL.md
    │   ├── agents/
    │   └── references/recipes.md
    ├── interactive-showcases/           tabs, accordions, carousels, demos
    │   ├── SKILL.md
    │   ├── agents/
    │   └── references/patterns.md
    └── design.how skills                unmodified copies, MIT, one folder each
        ├── ui-review/
        ├── make-font/
        ├── token-mapping/
        ├── build-design-system/
        ├── migrate-design-system/
        ├── component-docs/
        ├── design-system-boss/
        ├── make-logo/
        └── make-motion/
```

The design.how folders sit directly in `skills/`, at the same level as the others.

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
├── compare/                 side-by-side tiles, diff heatmaps, report.json
└── motion/
    ├── reference/           probe of the original: summary.md, report.json, contact sheets
    └── build/               probe of your new site, compared with the reference
```

## The scripts

You can run every script by hand. Each one prints `--help`.

| Script | What it does | Example |
|---|---|---|
| `capture.mjs` | Full-page screenshots per viewport, copy, HTML, images, metadata, through Context.dev | `node capture.mjs https://example.com` |
| `slice.mjs` | Cuts a full-page screenshot into overlapping 900px tiles and an overview | `node slice.mjs .rea/reference/desktop.png` |
| `probe.mjs` | Opens a page in a local headless browser and records its animations, hover and press states, and interactive widgets | `node probe.mjs https://example.com` |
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

### The probe

`probe.mjs` is how the agent sees what a screenshot cannot show. It loads the page, watches the first seconds, scrolls from top to bottom, hovers and presses the controls, and clicks through tabs, accordions, and carousels. It is read-only: after the page loads it blocks every non-GET request and it never submits a form.

It writes a readable `summary.md`, a full `report.json`, and contact sheets (`load-filmstrip.png`, `scroll-reveals.png`, `hover-states.png`, `tabs-N.png`, `accordion-N.png`, `carousel-N.png`).

Run it on the original, then on the build with `--against`, and it prints the two side by side:

```text
node probe.mjs http://localhost:3000 --out .rea/motion/build --against .rea/motion/reference/report.json

Compared with .rea/motion/reference/report.json
Measure                      other   this
onLoadAnimations                 7      0   <- differs
loopingAnimations                1      0   <- differs
scrollTriggeredAnimations        2      0   <- differs
stickyBarsThatChange             1      0   <- differs
hoverResponding                  3      0   <- differs
tabSets                          1      1
tabSetsWorking                   1      0   <- differs
accordionItemsWorking            2      0   <- differs
carouselsWorking                 1      0   <- differs
```

| Option | Use it when |
|---|---|
| `--against <report.json>` | Comparing the build with the original |
| `--reduced-motion` | Checking the reduced-motion version of the build |
| `--viewport 390x844` | Probing the mobile layout |
| `--no-interact` | You only want animations, without hovering or clicking anything |

## Limits

- **One URL is one page.** For a multi-page site, give the agent each URL. It adds them as routes in the same project.
- **Public pages only.** Pages behind a login, paywall, or bot challenge are out of scope, and the skills will not try to get around them. If a site blocks the probe's headless browser, motion and widget states are inferred from the screenshots and reported as inferred.
- **Page height.** Context.dev caps a screenshot at 40 megapixels, about 27,000px of page at 1440px wide.
- **Lazy content.** Without `--scroll`, sections that only load while scrolling can come back blank.
- **What the probe cannot see.** Motion inside canvas, WebGL, Lottie, and video; effects that follow the pointer; tabs and sliders built from plain `div`s without ARIA roles. The agent looks for those in the screenshots. Canvas and video scenes are kept as media unless you ask for a rebuild.
- **Fonts.** Commercial fonts are not copied from the original site. The agent uses a licensed or open equivalent and reports the substitution.
- **Behavior.** Widgets on the page work. Back ends, real forms, accounts, and payments are not recreated.
- **Your responsibility.** Only clone sites whose brand, copy, and images you have the right to reuse.

## Support the project

REA-Web is free and open source. If it saves you time, you can support its development:

[![GitHub Sponsors](https://img.shields.io/badge/GitHub%20Sponsors-sponsor-ea4aaa?style=flat-square&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Atharvsinh-codez)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-ffdd00?style=flat-square&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/athrix_codes)

- GitHub Sponsors: <https://github.com/sponsors/Atharvsinh-codez>
- Buy Me a Coffee: <https://buymeacoffee.com/athrix_codes>

## Credits

- [`design-to-code`](https://github.com/Atharvsinh-codez/skills) by Atharv Jadav. The copy in `skills/design-to-code/` is taken from commit `8148865` of that repository, unmodified, under its MIT license.
- [Context.dev](https://www.context.dev) for the capture API.
- [design.how](https://design.how) skills by Arlan Marat ([source](https://github.com/arla6ka/design.how), MIT). The nine skill folders are unmodified copies taken from design.how on 2026-12-16, each with the upstream `LICENSE`.

## License

[MIT](LICENSE)
