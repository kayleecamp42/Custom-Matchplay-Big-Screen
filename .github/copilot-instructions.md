# Copilot instructions for Abari Tournament Manager

This repository is based on **Custom-Matchplay-Big-Screen** and inherits its architectural constraints.

## Key guides

**Start here:**
- [CLAUDE.md](../CLAUDE.md) — Overview and delivery model for this testing repository
- [AGENTS.md](../AGENTS.md) — Contributor invariants, testing requirements, README update rules
- [docs/DELIVERY_MODEL.md](../docs/DELIVERY_MODEL.md) — Review verdicts, merge rules, authorship trailers
- [docs/STATE.md](../docs/STATE.md) — Current progress, known gaps, porting readiness

**Architecture and design guardrails:**
- [docs/ARCHITECTURE_AND_GUARDRAILS.md](../docs/ARCHITECTURE_AND_GUARDRAILS.md) — Backend security, proxy allowlist, Finals layout, tournament semantics, testing checklist

## Critical invariants (from Custom-Matchplay-Big-Screen)

- Backend binds to `127.0.0.1` only. Do not enable LAN/`0.0.0.0`, wildcard CORS, or non-local Host/Origin.
- `npm start` must keep starting both the Express proxy and Vite from one terminal.
- Match Play API upstream is exactly `https://api.matchplay.events/api/...` (host and `/api` prefix).
- `MATCHPLAY_TOKEN` stays server-side in `.env`. Never expose it in frontend code, storage, logs, errors, tests, commits, or docs.
- Never serve the project root (no `express.static(__dirname)`).
- The API proxy is an allowlist in `proxyPolicy.js`. To support a new endpoint, add it there **and** add a positive test in `test/proxy.test.js`.
- Official Match Play standings `position` decides ranking and ties; strike counts only decide knockout completion.
- Preserve the Finals layout rules (current round only, vertically stacked groups, no whole-page scaling).

## How to work

1. Read the relevant source first. State your scope and a short plan; prefer small diffs over rewrites.
2. Don't change unrelated code (no restyling or scoring rewrites during an unrelated security fix).
3. Run `npm test` and `npm run build` before proposing a change, and `npm audit` for dependency or security work.
4. Add tests for new behavior, including negative cases for security changes.
5. Never commit `.env`, `node_modules`, `dist`, or screenshots showing private settings.
6. After every change, check whether README.md needs updating.

## Porting to public

When a feature is complete:

1. Mark PR field: **Port to public: yes / no / later**
2. If "yes," create a companion PR in [Custom-Matchplay-Big-Screen](https://github.com/kayleecamp42/Custom-Matchplay-Big-Screen)
3. Include porting notes: what it does, why it's safe, testing performed
4. Keep the public PR small and scoped

## Safety rules

- Real event data only at runtime; tests use synthetic fixtures
- No secrets (tokens, `.env`, real player data) in commits, logs, or screenshots
- Backend token stays server-side; never in frontend code or storage
- All new endpoints: allowlist in `proxyPolicy.js` + test in `test/proxy.test.js`

**For private repositories:** Report security vulnerabilities using GitHub's **Security → Report a vulnerability** form, not public issues.
