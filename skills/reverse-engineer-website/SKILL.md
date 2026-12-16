---
name: reverse-engineer-website
description: Rebuilds a live public website as a 1:1 coded copy from nothing but its URL. Use when the user pastes a website link and asks to "clone this website", "reverse engineer this site", "copy this landing page", "rebuild this URL in Next.js", "make the same website as this link", or "recreate this page 1:1". Captures high-quality full-page screenshots (hero to footer) plus copy, images, and metadata through the Context.dev API using the user's API key, rebuilds the page as real responsive code with the design-to-code skill (Next.js recommended, Vite or another stack on request), then runs a side-by-side screenshot comparison against the original and fixes every visible difference before handing over.
---

# Reverse engineer a website

Turn one URL into a working, responsive codebase that looks the same as the original page.

```text
URL -> Context.dev capture -> design-to-code build -> side-by-side compare -> fix -> hand over
```

- **IS:** a URL-driven pipeline that captures the reference, delegates the build to `design-to-code`, and proves the match with rendered comparisons.
- **IS NOT:** a scraper that copies the site's source code, a screenshot pasted behind a page, or a way around logins, paywalls, or bot protection.

## What this skill depends on

- **`design-to-code` skill.** It ships next to this skill at `../design-to-code/SKILL.md`. Read it before building and follow it in full. This skill only adds the capture step in front of it and the comparison scripts behind it. If it is missing, tell the user to install it from this repository and stop.
- **Context.dev API key.** Required for screenshots. The user supplies it. See step 2.
- **Node.js 20 or newer** and a Chromium-based browser for the build screenshots.

`SKILL_DIR` below means the directory that holds this file. Install the script dependencies once:

```bash
npm install --prefix "$SKILL_DIR/scripts"
```

All scripts print `--help`. Run them from the project root so `.rea/` lands there.

## Progress checklist

Copy and maintain this checklist:

```text
Reverse-engineering progress:
- [ ] 1. Confirm the URL, the scope, and the stack
- [ ] 2. Get the Context.dev API key and store it safely
- [ ] 3. Capture the reference (full-page screenshots, copy, images, metadata)
- [ ] 4. Slice and inspect every reference tile
- [ ] 5. Scaffold the project and build with design-to-code
- [ ] 6. Screenshot the build and compare side by side
- [ ] 7. Fix differences and re-compare (at least two passes)
- [ ] 8. Run project checks and hand over with a readiness verdict
```

## 1. Confirm the URL, the scope, and the stack

- Take the URL exactly as the user gave it. One URL is one page. For more pages, repeat steps 3 to 7 per route inside the same project.
- Ask which stack to use, in one question, with **Next.js as the recommended default**. Offer Vite + React as the second option and accept any other stack the user names. If the user has no preference or does not answer, use Next.js. Setup commands are in [build-stack.md](references/build-stack.md).
- If the working directory already holds a project, build inside it and keep its framework and conventions. Otherwise create a new folder named after the site, for example `acme-com/`.
- Refuse pages behind a login, paywall, or bot challenge. Do not rebuild sign-in, checkout, or payment screens as working forms: keep them inert, as `design-to-code` requires.
- Tell the user once, briefly, that they are responsible for having the right to reuse the original site's brand, copy, and images.

## 2. Get the Context.dev API key

Check first; ask only when it is missing:

1. `CONTEXT_DEV_API_KEY` in the environment, or
2. a `CONTEXT_DEV_API_KEY=...` line in `.rea/.env`, `.env.local`, or `.env` in the project root.

When there is no key, ask the user:

> I need your Context.dev API key to take full-page screenshots of the site. You can create a free key at https://www.context.dev/signup. Paste it here, or export `CONTEXT_DEV_API_KEY` in your terminal and tell me when it is set.

When the user pastes the key, write it to `.rea/.env` as `CONTEXT_DEV_API_KEY=<key>` and make sure `.rea/.env` is ignored by git (the capture script adds `.rea/.gitignore` for this).

Key handling rules:

- Never repeat the key back, print it, log it, or pass it as a command-line argument.
- Never write it into the generated website, its `.env` files, commits, or the handoff message.
- The scripts read the key themselves. You never need to put it in a command.

## 3. Capture the reference

```bash
node "$SKILL_DIR/scripts/capture.mjs" "<url>"
```

This calls Context.dev once per viewport and writes to `.rea/reference/`:

| File | What it is | Use it for |
|---|---|---|
| `desktop.png` | Full-page screenshot at 1440x900, hero to footer | The primary visual target |
| `mobile.png` | Full-page screenshot at 390x844 | The mobile visual target |
| `page.md` | The page's text as Markdown | Exact copy. Never retype copy from pixels when it is here |
| `page.html` | Rendered DOM | Evidence only: font family names, link targets, heading order, alt text |
| `images.json` and `assets/` | Every image on the page with size and type, downloaded locally | Logos, photos, illustrations to place in the build |
| `metadata.json` | Title, description, Open Graph, favicon | `<head>` metadata |
| `manifest.json` | Viewports, real image sizes, warnings, credits used | The verification manifest |

Read `manifest.json` after every capture and act on its `warnings`.

Useful options (full list: [context-dev.md](references/context-dev.md)):

- `--viewports desktop,tablet,mobile` adds a tablet capture.
- `--scroll` scrolls the whole page first so lazy-loaded and scroll-revealed sections render. It needs a paid Context.dev plan. Use it when tiles show blank or half-loaded sections.
- `--wait-for 5000` or `--wait-for "main"` for slow pages.
- `--theme dark`, `--dismiss-popups`, `--country us`.

When the capture fails, the script says why and what to try. Relay key and plan problems to the user instead of guessing. Do not fall back to a lower-quality reference silently.

`page.html` is evidence, not source. Do not copy its markup, class names, scripts, trackers, or analytics into the build.

## 4. Slice and inspect every tile

A full-page screenshot is too tall to read in one look. Cut it into viewport-sized tiles and view each one:

```bash
node "$SKILL_DIR/scripts/slice.mjs" .rea/reference/desktop.png
node "$SKILL_DIR/scripts/slice.mjs" .rea/reference/mobile.png
```

- Open `overview.png` first for section order and rhythm.
- Then open **every** `tile-NN.png` with your image viewer, top to bottom. Do not skip tiles and do not rely on file names or `page.md` alone.
- Record the section list with its y-range, the fonts, colors, spacing, and assets, as the evidence ledger in `design-to-code` describes.

## 5. Build with design-to-code

Read `../design-to-code/SKILL.md` now and follow it with these fixed choices:

- **Source mode:** reference reconstruction. The Context.dev screenshots are the authoritative reference. Never generate a substitute design.
- **Live-site inspection:** already done by step 3. Use `.rea/reference/` instead of driving a browser against the original site.
- **Copy:** take it from `page.md`. **Images:** use the files in `.rea/reference/assets/`, copied into the project's public folder under descriptive names. **Metadata:** from `metadata.json`.
- **Fonts:** identify the families from `page.html` and the tiles, then load licensed or open equivalents as `design-to-code` instructs. Do not copy font files from the original site.
- **Stack:** the one chosen in step 1, scaffolded per [build-stack.md](references/build-stack.md).

Build from macro to micro: page shell and section heights first, then the header and hero, then type, then assets, then details, then the mobile layout.

## 6. Screenshot the build and compare

Start the dev server, then capture the build at the same viewports the reference used:

```bash
node "$SKILL_DIR/scripts/snapshot.mjs" http://localhost:3000
node "$SKILL_DIR/scripts/compare.mjs" .rea/reference/desktop.png .rea/build/desktop.png --out .rea/compare/desktop
node "$SKILL_DIR/scripts/compare.mjs" .rea/reference/mobile.png .rea/build/mobile.png --out .rea/compare/mobile
```

`compare.mjs` writes, per viewport:

- `overview.png`: the whole reference next to the whole build.
- `tile-NN.png`: reference on the left, build on the right, for each 900px band.
- `tile-NN-diff.png`: the pixel-difference heatmap for that band.
- `report.json`: mismatch percentage per tile, the height difference, the first diverging tile, and the worst tiles.

Look at the images. The percentages only tell you where to look.

## 7. Fix and re-compare

Follow [comparison-loop.md](references/comparison-loop.md). In short:

1. Open `overview.png`. Fix missing sections, wrong order, and wrong section heights first.
2. Open the first diverging tile, then the worst tiles. Name the largest difference in each.
3. Fix root causes in this order: content, geometry, fonts and wrapping, images, spacing, color and surfaces, details.
4. Run `snapshot.mjs` and `compare.mjs` again and confirm the difference is gone and nothing else moved.
5. Use `--crop x,y,w,h` for a full-resolution close-up when type, icons, or spacing need a closer look.

Complete **at least two** full compare-and-fix passes for desktop and for mobile. Keep going while a normal viewer could spot a difference at a glance. Stop after six passes without progress and report what remains.

Also read `.rea/build/snapshot.json`: fix console errors, failed requests, and any horizontal overflow it reports.

## 8. Hand over

Run the project's own checks (lint, typecheck, production build) and fix what your work broke. Then report:

- The project path, the stack, and the command that starts it.
- The original URL and the viewports compared.
- The final overall mismatch and height difference per viewport, and where the comparison images are.
- Every substitution: fonts, images that could not be downloaded, dynamic content, emoji replaced by SVG.
- Exactly one verdict from `design-to-code`: READY, READY WITH SUBSTITUTIONS, NOT READY, or UNVERIFIED.

Never call the result 1:1, exact, or pixel-perfect unless the final comparison supports it. If the comparison could not run, the verdict is UNVERIFIED.

## Rules that are easy to break

| Shortcut thought | Required response |
|---|---|
| "I can skip the key and screenshot it myself" | The Context.dev capture is the reference. Ask for the key. |
| "The overview is enough" | Open every tile. Details live at full resolution. |
| "I will copy the site's HTML and CSS" | Rebuild from the visual evidence. `page.html` is for facts only. |
| "The mismatch number is low, so it is done" | Open the side-by-side tiles. A shifted section can hide behind an average. |
| "The mismatch number is high, so it is broken" | Check the first diverging tile. One height error shifts everything below it. |
| "Mobile was not asked for" | The user gets a responsive site. Capture and compare mobile every time. |
| "The build compiles" | A compiling build proves nothing. Compare the rendered pages. |
