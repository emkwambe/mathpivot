# Claude Code prompt — Sprint 1 (Credibility, quick wins, Winter fast-track)

> Paste everything below the line into Claude Code, started in the repo root. First replace `{{REPO_PATH}}` (expected: `C:\Users\HP\Documents\mathpivot`) and `{{BASE_BRANCH}}` (the branch Vercel deploys to production).

---

You are implementing **Sprint 1** of the MathPivot website changes. The repo is at `{{REPO_PATH}}`. The planning documents are in `{{REPO_PATH}}/strategypivot Dec_2026/`.

## 0. Read first (in this order) — no code until you have
1. `strategypivot Dec_2026/MathPivot_Implementation_Directive.md`: **binding**. It beats every other document.
2. `strategypivot Dec_2026/docs/directive-amendments-2026-12-08.md`: owner-approved amendments A1–A5, **binding** with the same weight as the Directive (even if the Directive file hasn't been updated yet).
3. `strategypivot Dec_2026/docs/s1-tickets.md`: **your scope**. Every ticket, approved-string key and acceptance criterion.
4. `strategypivot Dec_2026/docs/qc-framework.md`: Definition of Done, QC gates, regression watch-list.
5. `strategypivot Dec_2026/docs/00-audit.md`: current state, conflicts, decision points DP-1…DP-6.
6. Source copy, only where a ticket cites it: `MathPivot_Clinic_Calendar_Pages.md` (Part 3, Part 4A), `MathPivot_Winter_Clinic_and_B2B_Fixes.md` (Part 2), `MathPivot_Execution_Kit.md` (Part B).
Do not read the Dossier for implementation. **Never modify any file in `strategypivot Dec_2026/`** except the `docs/` progress log below. Never `git add` that folder (it's untracked on purpose and contains a large .exe).

## 1. Inspect the repo before changing anything
- Confirm the stack (Next.js App Router version, how public pages are grouped, `src/middleware.ts` `PUBLIC_ROUTES`, `next.config.*`, `src/lib/summer-season.ts`, `src/app/actions/leads.ts`, `src/lib/email/index.ts`, the `leads` table and the `lead_source` enum in `supabase/migrations/`).
- Confirm the files named in each ticket still contain the lines quoted. If a ticket's assumption is wrong (a file moved, a string isn't where the ticket says, the stack can't do what the ticket asks), **stop and report it as a decision point**. Don't improvise a workaround.
- Create branch `sprint-1` from `{{BASE_BRANCH}}`. Run `npm run lint`, `npm run build`, `npm run test:unit` once for a baseline and note any failures that already exist.

## 2. Implement in this exact order (reversible content first, then structure)
**Batch A, content:** S1-01, S1-02, S1-03, S1-04, S1-05, S1-07, S1-06, S1-09, S1-10
**Batch A, structural (Winter fast-track):** S1-11, S1-12
**Then:** S1-13 (templates + dry-run script only), S1-14, S1-15, S1-08 (code part; leave verified ranges/date as `TODO(owner)` until the owner supplies them)

Rules for every ticket:
- Use the approved strings from the s1-tickets table **verbatim** (copy and paste, keep the em dashes). Never write a statistic, price, percentage, date or claim that isn't in that table or the ticket text. If you think one is needed, stop and ask.
- **DP-6 hold:** don't ship the phrase "roughly half the cost" anywhere (S1-06, S1-07) until the owner rules. Ship the rest of those tickets.
- Touch only the files the ticket lists. If another file must change, explain why in the commit body. No drive-by refactors, formatting sweeps, dependency upgrades or "while I'm here" fixes. Report anything suspicious instead of fixing it.
- `src/middleware.ts`: only add `/winter-eoc-reset` to `PUBLIC_ROUTES`. Change nothing else there.
- No database migrations this sprint (S1-11 deliberately uses `source: "website"` + `sourceDetail`).
- Don't touch: Stripe/payment code, the statement descriptor, Privacy/Terms, COPPA/FERPA text, the diagnostic flow or grade-picker URLs, the /summer form, `summer-season.ts` (import from it, don't edit it).
- **Never send email.** Build `scripts/send-reactivation.ts` with dry run as the default; run only the dry run. The owner runs `--send` after approving. If the owner's postal address isn't provided, leave `TODO(owner): postal address` in the footer and list it as a blocker.
- One commit per ticket: `S1-<nn>: <title>`.

## 3. Self-check after each ticket (required)
For each ticket, re-read its acceptance criteria and verify each item with a command or a rendered-page check (run `npm run dev` or `npm run build && npm start` and fetch pages logged out). Record evidence in `strategypivot Dec_2026/docs/s1-progress.md` (create it; append only): ticket ID, files changed (`git diff --stat`), each criterion with ✅/❌ and the evidence. A ticket with any ❌ isn't done. Fix it or report why.

## 4. Sprint-level gates before you report done
- Content gate (qc-framework §2): forbidden list returns nothing; all required strings present.
- Consistency gate (§3): prices, coach earnings, clinic dates only in `src/lib/clinic-calendar.ts`.
- Technical gate (§4): `/winter-eoc-reset` and `/how-it-works` behave logged out as specified; dashboard routes still require login; forms submit on the local or preview environment; one H1; labeled inputs.
- `npm run lint`, `npm run build`, `npm run test:unit`, `npm run test:e2e` pass (or fail only on the baseline failures noted in step 1). Add the Playwright test from S1-12 and unit tests from S1-11.
- Regression watch-list (§6): run `git diff {{BASE_BRANCH}} --stat` and confirm no watch-list file changed.

## 5. Report back (final message)
- A table: ticket → status (done / blocked) → evidence pointer in `s1-progress.md`.
- Every decision point or blocker you hit (with file and line).
- Exact owner actions still needed: postal address (S1-13), verified /compare ranges + date (S1-08), DP-6 ruling, dry-run counts for 2A/2B, approval to deploy Batch A by **Dec 10**.
- Don't merge to `{{BASE_BRANCH}}` and don't deploy. Push `sprint-1` and open a PR (or tell the owner the branch is ready if no remote access).
