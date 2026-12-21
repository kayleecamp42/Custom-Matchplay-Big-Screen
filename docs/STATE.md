# Abari Tournament Manager — State and Porting Readiness

**Last updated:** December 21, 2026

This document tracks in-progress features, known gaps, and readiness for porting features back to the public [Custom-Matchplay-Big-Screen](https://github.com/kayleecamp42/Custom-Matchplay-Big-Screen).

## Overview

Abari Tournament Manager is a **private testing ground** for custom features and extensions to Matchplay Big Screen. Features here are tested before being proposed for inclusion in the public repository.

**Repository:** https://github.com/kayleecamp42/Abari-Tournament-Manager (private)  
**Base project:** https://github.com/kayleecamp42/Custom-Matchplay-Big-Screen (public)  
**Current phase:** Initial setup and delivery model adoption

## Current status

### Completed
- ✅ Repository created and initialized from Custom-Matchplay-Big-Screen main branch
- ✅ Delivery model adopted: APPROVED/CHANGES REQUESTED/BLOCKED verdicts, explicit merge rules, authorship trailers
- ✅ Documentation setup: CLAUDE.md, DELIVERY_MODEL.md (this file), PR template with "Port to public" field
- ✅ Security guardrails documented: secrets policy, loopback-only binding, proxy allowlist
- ✅ AGENTS.md inherited from public repository (Custom-Matchplay-Big-Screen)

### In progress
- 🔄 Proxy allowlist refactor from public PR #2 (security hardening pass)
- 🔄 Test suite verification (`npm test` coverage for new proxy endpoints)

### Planned / Not yet started
- ⏳ Feature 1: [Describe your first planned feature]
- ⏳ Feature 2: [Describe your second planned feature]
- ⏳ Documentation sync: Keep architecture guide in sync with any design changes

## In-progress work

### Proxy allowlist security hardening
**Status:** In progress  
**Branch:** `feature/proxy-allowlist` (or similar)  
**What:** Restrict API proxy to an allowlist (from public PR #2), fix CodeQL SSRF alert  
**Tests:** `npm test` suite covering valid routes, traversal/encoding tricks, bad Host/Origin, redirect attempts  
**Expected completion:** [When ready]  
**Port to public:** Yes (ready when this branch completes)  
**Notes:** This work is based directly on public PR #2; no new endpoints, just security hardening.

---

## Known gaps and limitations

### Not yet tested in this codebase
- 🔲 Live Match Play integration (requires valid token and test event)
- 🔲 Finals layout edge cases (two-division with long names, oversized fonts)
- 🔲 WebSocket reconnection and missed-event recovery
- 🔲 Small-screen responsive behavior (<1366×768)

### Design constraints to preserve
1. **Backend:** Loopback-only (`127.0.0.1`), no wildcard CORS, Bearer token server-side.
2. **API:** Match Play base is `https://api.matchplay.events/api/...` (host + prefix). Allowlist in `proxyPolicy.js`.
3. **Finals:** Current round only, vertical groups, readable at ≥1366×768.
4. **User flow:** `npm start` runs both backend and frontend; no mandatory second terminal, database, or cloud.

Changing these requires architect review and documentation updates.

---

## Porting readiness matrix

Use this table to track which features are ready to propose back to the public repository:

| Feature | Status | Tests | Docs | Live verified | Porting verdict |
| --- | --- | --- | --- | --- | --- |
| Proxy allowlist | In progress | 🔄 | 🔄 | ⏳ | Blocked on completion |
| [Next feature] | Planned | ⏳ | ⏳ | ⏳ | — |

**Legend:**  
✅ = Done and verified  
🔄 = In progress  
⏳ = Planned / not started  
❌ = Not applicable / deferred

**Porting verdict options:**
- **Ready now:** No blockers; propose to public immediately.
- **Ready with notes:** Propose, but include caveats (e.g., "tested on Windows only").
- **Needs more testing:** Complete additional verification before proposing.
- **Blocked on:** Awaits another feature or external work.
- **Abari-only:** No plans to port; repo-specific feature or experiment.

---

## Review and approval flow

All work follows the **Delivery Model** (see [docs/DELIVERY_MODEL.md](./DELIVERY_MODEL.md)):

1. **Feature branch** from `main`
2. **PR with detailed description** (use template in `.github/pull_request_template.md`)
3. **Review verdict:** APPROVED / CHANGES REQUESTED / BLOCKED
4. **Merge after APPROVED + Kaylee's go-ahead**
5. **Mark porting verdict** in this document (and PR)

---

## Contacts and escalation

- **Kaylee Campbell** — Architect, merge authority, Custom-Matchplay-Big-Screen owner
- **This repository** — Feature incubation and testing before public proposal

---

**Next steps:**
1. Complete proxy allowlist work and merge.
2. Update this STATE.md with new feature blockers and porting readiness.
3. Plan first feature-specific testing (live Match Play verification, etc.).
