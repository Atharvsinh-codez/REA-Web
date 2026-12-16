# design.how skills

[design.how](https://design.how) publishes a set of open design skills (MIT, by Arlan Marat, source: https://github.com/arla6ka/design.how). They are optional companions to this skill. They are installed with a command, not copied into this repository, so they stay up to date with their source.

## Contents

- Install
- Which skill is used where
- Rules when using them in a clone

## Install

The user can run:

```bash
npx skills@latest add https://design.how
```

That opens a picker for the skills and the agents to install them for.

When you (the agent) run it, use the non-interactive form and install only what this workflow uses. Ask the user before installing: these are third-party skills that run with the agent's permissions.

```bash
npx --yes skills@latest add https://design.how --skill ui-review --skill make-font --yes
```

- Add `--global` to install for the user instead of the current project.
- `--skill '*'` installs all of them.
- The project install writes the skills to `./.agents/skills/<name>/`, links them for agents that use their own folder, and records them in `skills-lock.json`.
- A skill installed during a session may not be listed until the agent restarts. Read `./.agents/skills/<name>/SKILL.md` directly in that case.

Check first whether a skill is already available before installing it again.

## Which skill is used where

| design.how skill | What it does | Use in this workflow |
|---|---|---|
| `ui-review` | Critiques a running build, accessibility included, and ranks what is broken | Step 10, as the last pass on the finished build at desktop and mobile width |
| `make-font` | Measures reference fonts and fits the closest open-licence font to them. Never copies outlines | Step 6, only when the original uses a commercial font and no open font is close enough to pass the comparison |
| `token-mapping` | Read-only report of hardcoded style values against the project's tokens | After step 8, when the user wants the clone cleaned up into tokens |
| `build-design-system` | Extracts tokens and components from an app's existing UI | After handover, when the user wants a design system from the clone |
| `component-docs` | Documents a component | After handover, on request |
| `migrate-design-system` | Moves screens onto an existing system's components | When the clone is built inside a project that already has a design system |
| `design-system-boss` | Routes vague whole-app design system requests to the others | Not used during a clone |
| `make-logo` | Makes a new logo | Not used during a clone. The original's logo is reused or replaced by the user |
| `make-motion` | Makes a motion video with Remotion | Not used for website animation. Use `web-animations` for that |

## Rules when using them in a clone

- The original site is the specification. A `ui-review` finding that would make the build look different from the original is reported to the user, not applied. Accessibility, keyboard, focus, and overflow findings are fixed, because those do not change the resting look.
- `make-font` output is a substitution. Record it in the handover like any other font substitute and re-run the comparison with it.
- Run the token and design-system skills only after the comparison is settled, and re-run the comparison afterwards. A refactor must not move pixels.
- These skills have their own instructions and scripts. Follow each skill's `SKILL.md` when you use it.
