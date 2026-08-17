# NOTES.md

## CLAUDE.md

I kept it to four short parts: a one-line description, the three npm scripts I run most (`dev`, `test`, `lint`), two real conventions (routes-per-resource under `routes/`, and all data access going through `db/store.js`), and a short architecture note tying `server.js`, `routes/`, and `db/store.js` together.

I left out anything derivable by just reading the code (e.g. exact route paths, the shape of the `User` object, ESLint rule details) and anything from the README that's about the course itself rather than the app. No secrets, no long pasted docs, no one-off task notes — just standing rules Claude would otherwise have to rediscover every session.

## Permissions

- **Allow**: `Bash(npm test:*)` and `Bash(npm run lint:*)` — safe, frequently run, no side effects beyond the working tree.
- **Ask**: `Bash(git push:*)` — I want a chance to review before anything leaves my machine.
- **Deny**: `Read(./.env)` and `Bash(git push --force:*)` — without the first, Claude could read real secrets out of a git-ignored file and potentially leak them into a response or a commit; without the second, a force-push during a routine "fix and push" request could silently overwrite remote history and destroy teammates' work.
