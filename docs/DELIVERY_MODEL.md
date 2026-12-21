# Delivery Model — Abari Tournament Manager

## Overview

Abari Tournament Manager uses an explicit delivery and review model to ensure quality, traceability, and architectural integrity. All work passes through **review with explicit verdicts**, **documented decisions**, and **safety guardrails** before merging.

**Key principle:** This is a testing ground for new features before porting to the public Custom-Matchplay-Big-Screen. The process prioritizes correctness and architectural consistency over speed.

## Review verdicts

Every pull request receives an explicit **verdict** from the reviewing architect:

### APPROVED
- The PR is complete and correct for the exact commit SHA shown.
- All tests pass, documentation is accurate, secrets are safe, and the design is sound.
- **Action:** PR merges **after Kaylee's separate go-ahead** (not automatically on approval).
- Kaylee reviews the approval and explicitly confirms the merge is authorized.

### CHANGES REQUESTED
- The PR needs revision before it can be approved.
- Specific changes are documented; resubmit for re-review.
- **Action:** Author makes the requested changes and pushes new commits (never force-push).

### BLOCKED
- The PR is blocked on external work, missing information, or an architectural conflict.
- Blocking reason is documented (e.g., "awaits completion of feature X," "incompatible with design decision Y").
- **Action:** Author addresses the blocker and requests re-review, or closes the PR.

## Merge rules

1. **Only APPROVED PRs merge.** A PR must have a final APPROVED verdict from the reviewer.
2. **Exact SHA requirement.** The approval is for the specific commit shown; new commits after approval require a re-review.
3. **Kaylee's go-ahead is separate.** After APPROVED is set, Kaylee confirms authorization to merge (may be asynchronous).
4. **No auto-merge.** Even with APPROVED, a human (Kaylee) explicitly confirms before the PR merges.
5. **Fast-forward preferred.** Use `git merge --ff-only` to merge main into PRs; rebase rather than merge commits.

## Commits and authorship

### Commit structure
- All work lands as **new commits**, never force-pushes or rewritten history.
- Commit messages are **clear and descriptive:**
  ```
  Scope: Title (one line, 50 chars max)

  Detailed explanation: what changed, why, and any important context.
  Include the ticket/issue if applicable.

  Written-by: AI Assistant <assistant@example.com>
  ```
  (or appropriate assistant identity if human-authored)

- When multiple commits are part of one PR, **each commit should be standalone and testable** (or at least not break intermediate states).

### Authorship trailers
Every commit includes a **Written-by trailer** (or equivalent **Co-authored-by**) to document who authored the work:

```
Written-by: Claude (Anthropic) <claude@anthropic.com>
```

or

```
Co-authored-by: Kaylee Campbell <kaylee@example.com>
Co-authored-by: Claude (Anthropic) <claude@anthropic.com>
```

This ensures transparency about AI-assisted work while preserving human accountability.

### Fixes as new commits
If review requests changes:
1. Author makes the changes in **new commits** (don't rewrite earlier commits).
2. Push the branch; the PR updates automatically.
3. Request re-review.
4. Once approved, the entire branch (all commits) is part of the approval.

## No AI cost tracking

This repository **uses AI assistance in development.** To keep the workflow lightweight and focused on quality, **costs are not tracked, measured, or billed per commit.** The assumption is that AI assistance is a normal part of modern development; focus on the output's correctness and design fit, not the tool's usage cost.

## Safety guardrails

### Secrets and private data
- **Never commit:** `.env` files, tokens, real player/tournament data, or screenshots of signed-in Match Play pages.
- **Tests use synthetic fixtures.** Mock all external API calls and Match Play data.
- **Credentials remain server-side.** `MATCHPLAY_TOKEN` lives only in `.env`, never in frontend code, `localStorage`, logs, or error responses.

### Code review checklist
Every PR review checks:

- ✅ `npm test` and `npm run build` pass (or notes what could not be tested)
- ✅ README is current (setup, commands, settings, behavior) if changes affect users
- ✅ Security invariants are preserved (no new CORS wildcards, no token leaks, loopback-only binding)
- ✅ Proxy allowlist is updated if new Match Play endpoints are used
- ✅ No secrets in diff, logs, or git history
- ✅ Commits are clean (no merge commits in feature branches; rebase if needed)
- ✅ Authorship trailers are present

### Architectural guard rails
Before proposing changes to these areas, **read the full architectural guide** in [AGENTS.md](../AGENTS.md):

1. **Proxy and routing:** Match Play API base is `https://api.matchplay.events/api/...` (host + `/api` prefix). All new endpoints go into `proxyPolicy.js` with tests. No arbitrary redirects with the token.
2. **Tournament semantics:** Match Play `position` decides official standings; strike counts are for knockout completion only.
3. **Finals layout:** Only current round, vertically stacked groups, readable at ≥1366×768. Many layout "fixes" have broken this in the past.
4. **Backend security:** `127.0.0.1` only, no wildcard CORS, Bearer token server-side in `.env`.
5. **User simplicity:** `npm start` runs both backend and frontend; no mandatory second terminal, database, or cloud account.

## Pull request template

All PRs follow the template in `.github/pull_request_template.md`:

```markdown
## Summary
<!-- What changed and why? Include scope and architectural implications. -->

## Port to public
- [ ] Yes, propose this feature for Custom-Matchplay-Big-Screen
- [ ] No, this is Abari-only or experimental
- [ ] Later, needs more testing first

## Checklist
- [ ] `npm test` and `npm run build` pass (or note what could not be tested)
- [ ] README reviewed and updated if needed
- [ ] `docs/ARCHITECTURE_AND_GUARDRAILS.md` updated if design rules changed
- [ ] New API endpoints added to `proxyPolicy.js` with tests
- [ ] No secrets (`.env`, tokens, real data, private screenshots) in diff
- [ ] Commits are clean and include authorship trailers
```

## Workflow steps (for contributors)

1. **Create a feature branch** from `main`:
   ```bash
   git checkout -b feature/my-new-feature
   ```

2. **Make changes, test locally:**
   ```bash
   npm install  # if dependencies changed
   npm test
   npm run build
   npm audit
   ```

3. **Commit with clear messages and trailers:**
   ```bash
   git commit -m "Scope: Brief title

   Detailed explanation.
   
   Written-by: Your Name <email>"
   ```

4. **Push and open a PR:**
   ```bash
   git push origin feature/my-new-feature
   # Create PR with the template; fill in all sections
   ```

5. **Respond to review:**
   - If CHANGES REQUESTED: make new commits, push, request re-review.
   - If BLOCKED: address the blocker or close the PR.
   - If APPROVED: await Kaylee's separate go-ahead and merge.

6. **Merge (after APPROVED + go-ahead):**
   ```bash
   git checkout main
   git pull origin main
   git merge --ff-only feature/my-new-feature
   git push origin main
   ```
   Then delete the branch.

## Communication and escalation

- **In PR comments:** Use clear, actionable language. Link to relevant docs or code.
- **Verdict comments:** Always include the verdict (APPROVED / CHANGES REQUESTED / BLOCKED) in the review summary.
- **Blocking issues:** Document why a PR is blocked and what unblocks it (e.g., "awaits #123" or "needs architect sign-off on X").
- **Async handoff:** Kaylee may review PRs asynchronously; plan for a 1–2 day turnaround.

## Examples

### Example: CHANGES REQUESTED
> **Verdict: CHANGES REQUESTED**
>
> Good start! Before we approve, please:
> 1. Add a test in `test/proxy.test.js` for the new `/api/venues` endpoint (see existing tests for structure).
> 2. Update `docs/ARCHITECTURE_AND_GUARDRAILS.md`, section 7, to list the new endpoint.
> 3. Confirm you tested with live Match Play data (or note that you could not).
>
> Push the changes as a new commit and request re-review.

### Example: APPROVED
> **Verdict: APPROVED**
>
> Excellent! All checks pass, the new proxy endpoint is properly tested and documented, and the layout changes preserve the intended Finals constraints.
>
> @kayleecamp42: Ready for go-ahead and merge.

### Example: BLOCKED
> **Verdict: BLOCKED on feature/scoring-refactor**
>
> This PR modifies tournament completion logic, which is entangled with the scoring refactor in #42. We need that PR to merge first to avoid conflicts.
>
> Once #42 is in main, rebase this branch and request re-review.

---

**Bottom line:** Explicit verdicts, documented decisions, and safety guardrails keep Abari Tournament Manager on track as a reliable testing ground for new Match Play display features.
