# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

A minimal Express API (in-memory data, no database) used as the starter project for the Claude Code course.

## Commands

- `npm run dev` — start the API on http://localhost:3000 with auto-reload (`node --watch`)
- `npm test` — run all tests (Node's built-in test runner + supertest); run a single file with `node --test tests/users.test.js`
- `npm run lint` — check code style with ESLint

## Conventions

- Routes live one file per resource under `routes/`, mounted in `server.js` (e.g. `routes/users.js` → `/users`). Add new resources the same way.
- All data access goes through `db/store.js`, not directly against the `users` array — it's the only module that touches storage.
- `server.js` exports the Express `app` without calling `.listen()` unless run directly (`require.main === module`), so tests can import it via supertest without opening a real port.

## Architecture

- Entry point: `server.js` wires middleware and mounts route modules.
- `routes/` — one Express router per resource (`users.js`, `health.js`).
- `db/store.js` — tiny in-memory data store; resets on every restart, stands in for a real database.
