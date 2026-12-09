# Claude Code prompt — Sprint 3 (Funnel and measurement)

> Paste everything below the line into Claude Code, started in the repo root. First replace `{{REPO_PATH}}` (expected: `C:\Users\HP\Documents\mathpivot`) and `{{BASE_BRANCH}}`. Start only after Sprint 2's committed tickets are live.

---

You are implementing **Sprint 3** of the MathPivot website changes. The repo is at `{{REPO_PATH}}`. The planning documents are in `{{REPO_PATH}}/strategypivot Dec_2026/`.

## 0. Read first — no code until you have
1. `strategypivot Dec_2026/MathPivot_Implementation_Directive.md` (binding) + `docs/directive-amendments-2026-12-08.md` (binding).
2. `strategypivot Dec_2026/docs/s3-tickets.md` (**your scope**).
3. `strategypivot Dec_2026/docs/qc-framework.md`, `docs/00-audit.md` (DP-1, DP-4 status), `docs/s1-progress.md`, `docs/s2-progress.md`.
4. `strategypivot Dec_2026/MathPivot_Clinic_Calendar_Pages.md`, Part 5 (chaining calendar: dates and audiences).
5. `strategypivot Dec_2026/MathPivot_Execution_Kit.md`, Part C: **only** the co-op sentence, and only if DP-1 is ruled.
Never modify the strategy documents. Never `git add` the `strategypivot Dec_2026/` folder.

## 1. Inspect before changing
- Existing email plumbing (`src/lib/email/`, `scripts/send-reactivation.ts` from Sprint 1), the `leads` schema and source values, and whatever tables record paying parents, clinic enrollment and diagnostic completion.
- Existing `sitemap`/`robots` handling and page metadata patterns in the App Router.
- For each audience in Calendar Part 5, decide whether the data to define it exists. If it doesn't (e.g., "homeschool lists", clinic "graduates" when attendance isn't recorded), **stop and list it as a decision point**. Never approximate an audience.
- Check DP-1 (co-op %) and DP-4 (email copy approval) status. If DP-1 isn't ruled, skip S3-08. With DP-4 unconfirmed, templates are DRAFT only.
- Create branch `sprint-3` from `{{BASE_BRANCH}}`; record baseline lint, build and test results.

## 2. Implement in this exact order
S3-04 → S3-06 → S3-07 → S3-05 → S3-01 → S3-02 → S3-03 → S3-09 → S3-08 (only if DP-1 is ruled)

Rules:
- **Email copy:** draft only from approved page copy and approved strings. No new statistics, prices, dates or claims. Dates come from `clinic-calendar.ts`. Mark each template `DRAFT — owner approval required`. Every email carries the compliance footer (reply-to-unsubscribe line + owner postal address) and UTM links.
- **Never send email.** Scripts default to dry run. You may run dry runs only.
- **Analytics:** no new vendor or third-party script. Attribution lives in `leads.source` / `source_detail` (append `;utm_source:…;utm_campaign:…;page:…`). The diagnostic flow and grade-picker URLs keep working exactly as before; you may only append a `from=<slug>` query parameter from clinic CTAs and record it.
- **Structured data:** built from config; emit no course instance when no dates are set; never hardcode dates or prices.
- **Co-op block (S3-08):** only the DP-1 percentage; never add the Kit's $429/$349 homeschool prices.
- Read-only scripts (segments, conversion report) must not write to the database.
- Touch only listed files; no drive-by fixes; one commit per ticket: `S3-<nn>: <title>`.

## 3. Self-check per ticket (required)
Verify each acceptance criterion (view-source checks for metadata and JSON-LD; dry-run output for segments and sends; staging submissions for attribution). Append evidence to `strategypivot Dec_2026/docs/s3-progress.md`.

## 4. Sprint-level gates
- Content gate on every email template (each number must be traceable to `clinic-calendar.ts` or the approved strings).
- Technical gate: unique titles and canonicals; JSON-LD validates; sitemap lists the shipped clinic URLs; no new third-party requests (check the network tab on one page).
- Regression watch-list: diagnostic flow, grade-picker URLs, payments, Privacy/Terms, COPPA/FERPA text unchanged.
- Lint, build, unit and e2e tests pass (baseline failures excepted).

## 5. Report back
- Ticket status table with evidence pointers.
- Segment counts from dry runs, plus every segment that couldn't be defined (decision points).
- The list of DRAFT templates awaiting owner approval, in send-date order. The **Jan 20** Spring announcement comes first.
- Don't merge, deploy or send. Push `sprint-3` and open a PR.
