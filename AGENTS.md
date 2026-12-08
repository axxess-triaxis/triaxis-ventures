# AGENTS.md

Guidance for AI coding agents (Claude Code, Codex, Copilot, Cursor and others) working in this repository.

## Purpose

The Triaxis Ventures website, a Wix site developed locally with the Wix CLI and Git Integration.

## Repository map

- `src/pages/`: page code
- `src/backend/`: backend web modules
- `src/public/`: shared front-end code
- `wix.config.json`: site connection

## Commands

```bash
npm install   # runs `wix sync-types`
npm run dev     # wix dev: local editor preview
npm run lint
```

## CI

No workflow; run `npm run lint` before pushing.

## Rules

- Pushing to the default branch syncs code to the Wix site; preview with `wix dev` first.
- Do not edit `wix.config.json` or `wix.lock` by hand.
- Never commit secrets, tokens or `.env` files; document new variables by name only.
- Keep changes small and focused; match the style of the surrounding code.

## Further reading

- `README.md`: Wix CLI setup
