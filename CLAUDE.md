# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

React + TypeScript app scaffolded with Vite. Package manager is npm.

- `npm run dev` — start the dev server
- `npm run build` — type-check (`tsc -b`) then production build
- `npm run lint` — lint with oxlint
- `npm run preview` — preview the production build
- `npm run format` — format with Prettier (no semicolons, single quotes; see `.prettierrc`)
- `npm run format:check` — check formatting without writing

No test framework is set up yet. There is no weather API integration yet — this is a fresh Vite scaffold with only the default template page.

A Husky pre-commit hook (`.husky/pre-commit`) runs `npm run format:check` and blocks the commit if any file isn't Prettier-formatted. Run `npm run format` to fix before committing.
