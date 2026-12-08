<p align="center">
  <img src=".github/banner.png" alt="Skills, by Dana Rocha" width="100%">
</p>

# UI Skills

Agent skills for design and product work, for Claude Code and other agents that read the `SKILL.md` format. Each skill is a folder with instructions, references and the scripts it runs.

## Skills

| Skill | What it does |
| --- | --- |
| [`create-flow-canvas`](skills/create-flow-canvas/SKILL.md) | Turns a web app's codebase into one interactive HTML canvas of its real screens, grouped into user flows, at mobile, tablet and desktop size. |

### create-flow-canvas

Give it a codebase and it gives you back one HTML file: every screen of the product, rendered from the real frontend code, laid out as frames on a canvas and grouped by user journey. The file opens on its own, with no server, login or backend.

It renders the app from a throwaway copy, with auth and data mocked, so it needs no account, credentials or running backend. The original repository gets one new folder, `.flow-canvas/`, at the end.

On the canvas you can:

- pan and zoom across all the screens at once
- switch between mobile, tablet and desktop
- switch states per screen: signed in or out, empty, error, an open dialog, each persona or plan
- follow connectors drawn from the links the screens actually have
- inspect a frame for its route, source file and components
- move frames and leave notes, which survive a regeneration
- read findings, each with the evidence in the code or capture that shows it

Use it to map, review, audit, document or hand off a product's screens and flows, or to regenerate an existing `.flow-canvas/`.

**Requirements:** Node 22 or newer, and Playwright (the skill installs it into a temp folder if it's missing). Next.js is the tested stack. Other React stacks such as Vite and Remix use the same path but are untested. Other frameworks work as best effort, without component names.

**Ground rules it keeps:** it works only in a copy, uses fake keys and invented data, blocks outside network during capture, and marks what it stubbed or couldn't reach instead of hiding it.

## Install

Copy the skill folder into your skills directory:

```bash
git clone https://github.com/danarocha-br/ui-skills.git
cp -R ui-skills/skills/create-flow-canvas ~/.claude/skills/
```

For a single project, copy it to `.claude/skills/` in that project instead.

## Use

Ask your agent in plain words, for example:

> Make a flow canvas of this app.

> Map all our screens and user flows in one place.

The skill also triggers on requests for a screen inventory, a flow map or a sitemap of screens.

## Repository layout

```
skills/
  create-flow-canvas/
    SKILL.md        the workflow the agent follows
    GLOSSARY.md     names used in the engine and docs
    references/     mocking, project files, capture format, engine, keyboard
    scripts/        capture, assemble, fidelity, validate, screenshot
    assets/         the canvas template
    tests/          tests for the engine and scripts
```

## License

[MIT](LICENSE) © 2026 Dana Rocha
