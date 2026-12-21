# Instructions for contributors and AI coding assistants — Abari Tournament Manager

**Abari Tournament Manager** is a private testing ground for custom Matchplay Big Screen features. It is based on **Custom-Matchplay-Big-Screen**, a localhost-only, read-only display for Match Play tournaments, run by non-programmer tournament directors. Keep it simple and beginner-friendly.

## Delivery model

This repository uses an explicit review and merge model:

- **Review verdicts:** APPROVED / CHANGES REQUESTED / BLOCKED (not auto-merge).
- **Merge rule:** Only APPROVED PRs merge after Kaylee's separate go-ahead for the exact SHA.
- **Fixes as new commits:** Never force-push or rewrite history.
- **Authorship trailers:** Every commit includes Written-by: or Co-authored-by: to document AI-assisted work.
- **No AI cost tracking:** Costs are not measured per commit; focus on output quality.

See [docs/DELIVERY_MODEL.md](docs/DELIVERY_MODEL.md) for the full flow.

## Critical invariants (preserved from Custom-Matchplay-Big-Screen)

**Before changing architecture, the API proxy, polling, scoring, or Finals layout, read [docs/ARCHITECTURE_AND_GUARDRAILS.md](docs/ARCHITECTURE_AND_GUARDRAILS.md).** It records intentional behavior and past regressions. Verify its claims against the current code, and update it when you change an intentional behavior.

- Backend binds to `127.0.0.1` only. Do not enable LAN/`0.0.0.0`, wildcard CORS, or non-local Host/Origin.
- `npm start` must keep starting both the Express proxy and Vite from one terminal.
- Match Play API upstream is exactly `https://api.matchplay.events/api/...` (host and `/api` prefix). `app.matchplay.events` is for web/QR links only.
- `MATCHPLAY_TOKEN` stays server-side in `.env`. Never expose it in frontend code, browser storage, logs, errors, tests, commits, or docs.
- Never serve the project root (no `express.static(__dirname)`).
- The API proxy is an allowlist in `proxyPolicy.js`. To support a new endpoint, add it there **and** add a positive test in `test/proxy.test.js`. Never forward raw `req.originalUrl`, never follow redirects with the token, never suppress a CodeQL alert instead of fixing it.
- Official Match Play standings `position` decides ranking and ties; strike counts only decide knockout completion.
- Preserve the Finals layout rules (current round only, vertically stacked groups, no whole-page scaling), event discovery and manual-ID fallback, the community QR fallback, the Settings gear/Ctrl+K, and assets centralized in `src/config.js` and `public/`.

## Safety guardrails

**Real event data only at runtime; tests use synthetic fixtures.** Never commit:
- Match Play tokens or `.env` contents
- Real player or tournament data
- Screenshots of signed-in pages or private Match Play dashboards

## How to work

1. Read the relevant source first. State the scope and a short plan; prefer small diffs over rewrites.
2. Don't change unrelated code (no restyling or scoring rewrites during a security fix).
3. Run `npm test` and `npm run build` before proposing a change, and `npm audit` for dependency or security work. Add tests for new behavior, including negative cases for security changes.
4. Say which checks you could not run. Never claim live Match Play verification unless it was actually done.
5. Never commit `.env`, `node_modules`, `dist`, or screenshots showing private settings.
6. Mark your PR: **Port to public: yes / no / later** (see template in `.github/pull_request_template.md`).

## Keep the README current

After **every** change, check whether [README.md](README.md) needs an update: setup steps, requirements, scripts and commands, `.env` settings, supported formats, user-visible behavior, or screenshots. Update it in the same pull request.

Do **not** put security or vulnerability fixes, advisories, or CodeQL details in the README. Describe them in the commit/PR description (and `docs/ARCHITECTURE_AND_GUARDRAILS.md` when they change design rules). Report vulnerabilities privately using GitHub's **Security → Report a vulnerability** form.

## References and further reading

- [CLAUDE.md](CLAUDE.md) — Overview and delivery model for this testing repository
- [docs/DELIVERY_MODEL.md](docs/DELIVERY_MODEL.md) — Detailed review flow, merge rules, and commit trailers
- [docs/STATE.md](docs/STATE.md) — Current progress and porting readiness
- [docs/ARCHITECTURE_AND_GUARDRAILS.md](docs/ARCHITECTURE_AND_GUARDRAILS.md) — Backend security, proxy allowlist, Finals layout, tournament semantics, testing checklist
