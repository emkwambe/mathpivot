# Claude Code prompt — Sprint 2 (Evergreen clinic calendar)

> Paste everything below the line into Claude Code, started in the repo root. First replace `{{REPO_PATH}}` (expected: `C:\Users\HP\Documents\mathpivot`) and `{{BASE_BRANCH}}`. Start only after Sprint 1 is merged and live.

---

You are implementing **Sprint 2** of the MathPivot website changes. The repo is at `{{REPO_PATH}}`. The planning documents are in `{{REPO_PATH}}/strategypivot Dec_2026/`.

## 0. Read first — no code until you have
1. `strategypivot Dec_2026/MathPivot_Implementation_Directive.md` (binding; §3 Clinic Calendar, §4 Do-Not-Touch).
2. `strategypivot Dec_2026/docs/directive-amendments-2026-12-08.md` (binding; A5 credit wording).
3. `strategypivot Dec_2026/docs/s2-tickets.md` (**your scope**, including the window data table).
4. `strategypivot Dec_2026/docs/qc-framework.md` and `docs/00-audit.md` (DP-2 status).
5. `strategypivot Dec_2026/MathPivot_Clinic_Calendar_Pages.md`, Parts 1–4: the source copy. Use it verbatim, with the A5 credit wording, and **exclude** any "Operating notes (internal)".
6. `strategypivot Dec_2026/docs/s1-progress.md`: what Sprint 1 actually built (`clinic-calendar.ts`, `ClinicWaitlistForm`, `sourceDetail` format).
Never modify the strategy documents. Never `git add` the `strategypivot Dec_2026/` folder.

## 1. Inspect before changing
- Re-read `src/lib/clinic-calendar.ts`, `src/lib/summer-season.ts` and **every importer of `summer-season.ts`** (flyers, admin summer-waitlist, persona). Their imports must keep working unchanged.
- Find the shared public nav and footer components (home page nav lives in `src/app/landing-page-client.tsx`; other public pages may have their own headers). List every place a "Clinics" link must go before editing.
- Check how Supabase migrations reach production (scripts, CI, manual). **S2-07 needs `00057_clinic_waitlist_source.sql` applied to production before any code that inserts `clinic_waitlist` is deployed.** If you can't confirm a safe order, split S2-07 into (a) migration-only PR and (b) code PR, and say so. That's a decision point; don't work around it.
- Check DP-2 in `00-audit.md` / the amendments file. If it isn't ruled, **skip S2-06** and report it as blocked.
- Create branch `sprint-2` from `{{BASE_BRANCH}}`; record baseline lint, build and test results.

## 2. Implement in this exact order
S2-01 → S2-02 → S2-08 → S2-04 → S2-03 → S2-07 → (stretch, if time) S2-05 → S2-06 (only if DP-2 is ruled)

Rules:
- **Single date source:** every clinic date lives in `src/lib/clinic-calendar.ts`. No date strings in page files or components. Unknown dates render the "Next session: [month]. Join the waitlist →" fallback from `nextMonthHint`. Don't invent dates. Use the owner's values or leave `TODO(owner)` with the fallback showing.
- **URLs:** /summer stays /summer. New routes: /clinics, /spring-test-sprint, /competition-intensives. Add each to `PUBLIC_ROUTES`, and change nothing else in middleware.
- **Copy:** verbatim from the Calendar doc, plus the A5 credit wording: Winter $150, Spring $100, Summer $75–150 per clinic, Intensives none. No new claims, statistics or prices.
- **/summer:** only the date block and footer cross-links change. Cards, prices, credits, form fields, grade options 5–11 and lead source `summer_clinic_waitlist` stay exactly as they are.
- **Waitlist:** additive enum migration only; **no UPDATE/backfill** of existing `leads` rows; the admin filter reads both Sprint 1 rows (`source='website' AND source_detail LIKE 'clinic_waitlist:%'`) and new `clinic_waitlist` rows.
- Touch only the files each ticket lists; no drive-by fixes; report anything suspicious.
- One commit per ticket: `S2-<nn>: <title>`.

## 3. Self-check per ticket (required)
Verify every acceptance criterion with commands or rendered pages (logged out). Append evidence to `strategypivot Dec_2026/docs/s2-progress.md`: ticket, `git diff --stat`, each criterion ✅/❌ with evidence. Include before/after screenshots or text diffs for /summer and /winter-eoc-reset to prove the only changes are the intended blocks.

## 4. Sprint-level gates
- Content gate and consistency gate (qc-framework §2–§3), especially the date check: date literals only in `clinic-calendar.ts` and tests.
- Technical gate (§4): all clinic routes return 200 logged out; cross-links resolve on all window pages and the hub; FAQ is keyboard operable; mobile 375 px has no horizontal scroll.
- Regression watch-list (§6): /summer waitlist still writes `summer_clinic_waitlist`; admin summer-waitlist page unchanged; flyers render; diagnostic and payments untouched.
- Lint, build, unit and e2e tests pass (baseline failures excepted). Add e2e coverage: each clinic route loads logged out, and the hub links to all four windows.

## 5. Report back
- Ticket status table (done / stretch-not-started / blocked) with evidence pointers.
- The migration deployment order you need from the owner (S2-07).
- Owner inputs still needed: spring-break dates, competition dates, DP-2 ruling.
- Don't merge or deploy. Push `sprint-2` and open a PR.
