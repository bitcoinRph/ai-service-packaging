# CLAUDE.md

This repo is the StartOS packaging guide for AI agents (Claude Code, Codex,
Hermes, OpenClaw). It holds Markdown only, so it has no build or tests.

- For packaging work, read `GUIDE.md`. It is the full guide and links to the
  detailed pages. It is not loaded here, because sessions that only clone this
  repo for other work should not carry it.
- Start9's official guide outranks `GUIDE.md` where they differ:
  <https://docs.start9.com/packaging> (`recipes.md` first).
- Check the SDK version on npm and in the package's `package.json` before you
  rely on a version-specific detail. `GUIDE.md` was written for SDK 2.x.
- Never install, sideload, update or restart a live StartOS service without the
  owner's approval of that exact action, because it changes a running server.
- When you change an API page, keep `GUIDE.md`, `AGENTS.md` and
  `ROOT_CLAUDE.md` in step, because each agent enters through a different file.
