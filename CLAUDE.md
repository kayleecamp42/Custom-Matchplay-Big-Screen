# Claude instructions for Abari Tournament Manager

## About this repository

**Abari Tournament Manager** is a private testing ground for custom Matchplay Big Screen features and extensions. It's based on **Custom-Matchplay-Big-Screen**, which is a localhost-only, read-only display for Match Play tournaments.

This repository tests new functionality before potentially porting it back to the public Custom-Matchplay-Big-Screen or sharing with the community.

## Delivery model

This project uses a structured delivery model with explicit review verdicts, documented decisions, and safety guardrails. Work is organized by architectural concerns (delivery, security, proxy, scoring, layout) rather than by task urgency.

**Key reviews are tagged APPROVED / CHANGES REQUESTED / BLOCKED.** Only APPROVED pull requests (reviewed for the exact SHA) merge after Kaylee's separate go-ahead. All fixes land as new commits, never force-pushes or rewrites. Each commit includes a **Written-by:** trailer documenting authorship.

**No AI cost tracking.** This repository uses AI assistance in development; costs are not measured or billed per commit.

**Real event data only at runtime.** Tests use synthetic fixtures. Never commit:
- Match Play tokens or `.env` contents
- Real player or tournament data
- Screenshots of signed-in pages or private Match Play dashboards

## Scope: approved architectural changes

Before proposing a change, understand what Custom-Matchplay-Big-Screen was designed to preserve:

1. **Backend security:** Loopback-only (`127.0.0.1`), no wildcard CORS, Bearer token stays server-side in `.env`.
2. **API proxy:** Allowlist-only in `proxyPolicy.js`; every new endpoint gets an automated test.
3. **Tournament semantics:** Match Play `position` decides official rank and ties; strike counts are only for knockout completion.
4. **Finals layout:** Current round only, vertically stacked groups, readable at small laptop resolution (1366×768).
5. **User simplicity:** `npm start` runs both backend and frontend from one terminal; no mandatory second terminal, database, cloud account, or Electron.

## Branching and pull requests

- Work on **feature branches** from `main`.
- All PRs require **detailed descriptions** including scope, testing performed, and incompatibilities.
- Add **Port to public: yes / no / later** field to the PR template: will this feature be proposed for the public Custom-Matchplay-Big-Screen?
- Tests must pass: `npm test` and `npm run build`.
- After every change, verify the README still matches reality.

## Code changes

1. **Read the relevant source first.** State your scope and a short plan; prefer small diffs over rewrites.
2. **Don't change unrelated code.** No restyling, refactoring of unaffected modules, or scoring rewrites during an unrelated security fix.
3. **Test thoroughly:** Run `npm test`, `npm run build`, and `npm audit`. Add tests for new behavior, including negative cases for security changes.
4. **Document limitations.** Say which checks you could not run (e.g., live Match Play verification, visual regression testing).
5. **Keep secrets safe.** Never commit `.env`, `node_modules`, `dist`, or screenshots showing private data.

## Documentation

- **[AGENTS.md](../AGENTS.md)** — Invariants, testing requirements, and rules for contributors.
- **[docs/DELIVERY_MODEL.md](../docs/DELIVERY_MODEL.md)** — How this repository works: verdicts, review flow, trailers, merge rules.
- **[docs/STATE.md](../docs/STATE.md)** — Current state: in-progress features, known gaps, and porting readiness.

For Custom-Matchplay-Big-Screen architecture and design guardrails, see [Custom-Matchplay-Big-Screen/docs/ARCHITECTURE_AND_GUARDRAILS.md](https://github.com/kayleecamp42/Custom-Matchplay-Big-Screen/blob/main/docs/ARCHITECTURE_AND_GUARDRAILS.md).

## Porting features back to public

When a feature is complete and stable:

1. Mark the PR field **Port to public: yes**.
2. Create a companion PR in [Custom-Matchplay-Big-Screen](https://github.com/kayleecamp42/Custom-Matchplay-Big-Screen) with identical changes (or adapted as needed).
3. Include porting notes in the public PR description: what this feature does, why it's safe, testing performed.
4. Keep the public PR small and scoped; use separate PRs for unrelated fixes.

## Questions or issues

- Consult [AGENTS.md](../AGENTS.md) for contributor invariants.
- Check [docs/STATE.md](../docs/STATE.md) for current progress and known limitations.
- Reference the architecture guardrails in the public repository for design decisions and regressions.
