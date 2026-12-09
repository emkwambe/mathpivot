# Sprint 1 tickets — Credibility, quick wins, Winter fast-track
**Dates:** Tue Dec 8 – Mon Dec 21, 2026 · **Hard dates:** Dec 10 deploy (batch A), Dec 12 email send, Dec 19 gate.
**Binding sources:** Directive §1–§5 + `directive-amendments-2026-12-08.md` (A1–A5).
**Every ticket also meets the Definition of Done in `qc-framework.md`.**
*Where an acceptance check says `grep` or `curl`, any equivalent tool (rg, Select-String, Invoke-WebRequest) is fine. What matters is the result.*

## Approved strings (copy exactly; referenced below by key)
| Key | String |
|---|---|
| `NAEP` | 72% of 8th graders scored below NAEP Proficient in math (NAEP 2024) — and 39% scored below NAEP Basic, the highest share ever recorded. |
| `NCES` | Only 43% of public schools offered tutoring by June 2025, and just 8% of students received the frequent, small-group tutoring the research supports (NCES School Pulse Panel). |
| `FEW` | Fewer than 1 in 10 students receives the kind of tutoring research supports. |
| `HS` | Homeschooling is the fastest-growing form of K-12 education — up roughly 5% a year (Johns Hopkins Homeschool Research Lab, 2025). |
| `MKT` | Families spend billions on tutoring every year. |
| `RES` | a research-aligned model: trained coaches, structured curriculum, and frequent sessions. *(A capital first letter is allowed when it starts a sentence.)* |
| `FUND` | Title I and state tutoring program reporting. |
| `BENCH` | Daily 1:1 high-impact tutoring programs cost $2,500–$4,000 per student per year (San Diego County Office of Education). |
| `COACH_HOME` | Earn up to ~$5,000/month with a full student portfolio |
| `COACH_CAREERS` | Up to ~$5,000/month at full capacity — a portfolio of 12–15 students across our three programs. Per-session compensation details are shared during the application process. |
| `PORTFOLIO` | 3–15 students |

**Forbidden anywhere in `src/` public pages after Sprint 1:** `73%`, `49%`, `6.8 billion`, `research-optimal` (any case), `ESSER`, `<2%`, `Less than 2%`, `lowest share`, `7,000`, `3-8 students`, `$200–$800`, `#1 outsourced`.

---

## Batch A — content (reversible), deploy Dec 10

### S1-01 · /partnerships: approved statistics and claims
- **Source:** Directive §1; Fixes 3A, 3B
- **Files:** `src/app/(public)/partnerships/page.tsx`
- **Change:**
  1. "Tutoring gap" stat cards: card 1 big figure `72%`, caption = `NAEP`. Card 2 big figure `43%`, caption = `NCES`. Card 3 big figure `1 in 10`, caption = `FEW`. Each big figure must appear inside its own caption string.
  2. "Small-cohort learning (5–6 students)" description → `RES` (sentence-cased).
  3. "State-aligned curriculum" description → "Questions and progressions map to your state's standards. Defensible for " + `FUND`
- **Acceptance:**
  - [ ] Rendered HTML of /partnerships contains `NAEP`, `NCES`, `FEW` verbatim.
  - [ ] Rendered HTML contains none of: `73%`, `49%`, `<2%`, `ESSER`, `research-optimal`/`Research-optimal`.
  - [ ] The partnership inquiry form (all fields, submit) is unchanged; a test submission on staging creates a lead.
- **Note (flag only, out of scope):** the subheading "Generic tutoring shows no results." is an unsourced claim. Not a statistic, so not in this ticket; listed for the owner under DP-3.
- **Depends on:** — · **Effort:** S

### S1-02 · /for/schools: approved statistics and claims
- **Source:** Directive §1; Fixes 3C
- **Files:** `src/lib/persona-landing-content.ts` (schools persona)
- **Change:** tutoring-gap items 1–3 → `NCES`, `NAEP`, `FEW` (in that order; item 4 unchanged). The "State-aligned assessments" description ends with "Defensible for " + `FUND`. The quote (line ~286) becomes: "Typically 5 students, never more than 6 — " + `RES`
- **Acceptance:**
  - [ ] Rendered /for/schools contains `NCES`, `NAEP`, `FEW` verbatim and the new quote.
  - [ ] No `73%`, `49%`, `ESSER`, `research-optimal`, `Less than 2%` in the rendered page or in `persona-landing-content.ts`.
  - [ ] Other personas (/for/homeschool etc.) render unchanged apart from S1-04.
- **Depends on:** — · **Effort:** S

### S1-03 · Home + /about: market-size line
- **Source:** Directive §1; Fixes 3D
- **Files:** `src/app/landing-page-client.tsx` (~485), `src/app/(public)/about/page.tsx` (~59)
- **Change:** replace only the sentence containing "$6.8 billion" with `MKT`. The rest of the paragraph is unchanged.
- **Acceptance:** [ ] `grep -rn "6.8" src/app` returns no copy matches · [ ] Both pages render `MKT` verbatim.
- **Depends on:** — · **Effort:** S

### S1-04 · /for/homeschool: statistics
- **Source:** Directive §1 (errata)
- **Files:** `src/lib/persona-landing-content.ts` (homeschool persona)
- **Change:** the quote becomes `HS`. In "The math cliff is real" item 3, delete the price parenthetical so it reads "Homeschool math curriculum is workbooks, not coaching." No other edits.
- **Acceptance:** [ ] Rendered page contains `HS` verbatim · [ ] No `#1 outsourced`, `$200`, `$800`, `4.9%` in the rendered page.
- **Depends on:** — · **Effort:** S

### S1-05 · Coach earnings: one standard sitewide
- **Source:** Directive §2 (decision 2026-12-08)
- **Files:** `src/app/landing-page-client.tsx` (~976, ~1016), `src/app/(public)/careers/page.tsx` (~64, ~113, ~159), `src/app/(public)/share/page.tsx` (~66), plus any other match from the sweep below.
- **Change:** home coach heading → `COACH_HOME`. Careers card title → "Up to ~$5,000/month at full capacity". Careers "Coaching economics" body → `COACH_CAREERS`. Careers portfolio item → "3–15 students across Foundation, Acceleration, and Advanced programs. …" (rest unchanged). /share line → `COACH_HOME`. Home portfolio card keeps "3–15" (normalize the hyphen to an en dash).
- **Sweep:** `grep -rniE "\$[0-9,]+ ?/ ?(mo|month)|per session|/hour|\$2[6-9]|\$30" src/app` over public, flyer and recruiting pages. Any coach-earnings figure other than `~$5,000` or a range other than 3–15 → change to the standard. Report every hit in the PR.
- **Acceptance:** [ ] Rendered home, /careers, /share contain the standard strings · [ ] No `7,000`, `3-8`, `3–8`, `3-12`, `12-15` (hyphen) in `src/` · [ ] The only coach-earnings dollar figure in public pages is `~$5,000`.
- **Depends on:** — · **Effort:** S

### S1-06 · /for/schools: pricing summary line
- **Source:** Directive §2 placement rule
- **Files:** `src/lib/persona-landing-content.ts` (`price: "Custom pricing"`, ~279) and the persona card component if needed
- **Change:** replace "Custom pricing" with "Programs start at $1,295 per student per semester." plus the link "See partnership pricing →" to `/partnerships#pricing`.
  - **HOLD on DP-6:** the clause "— roughly half the cost of daily one-on-one tutoring programs" is **not** shipped until the owner rules on DP-6 (the arithmetic doesn't support it; see the audit).
- **Acceptance:** [ ] No "Custom pricing" on /for/schools · [ ] Line rendered, link resolves to the pricing section on /partnerships · [ ] No full pricing table on /for/schools.
- **Depends on:** S1-07 (anchor) · **Effort:** S

### S1-07 · /partnerships: publish institutional pricing bands
- **Source:** Directive §2; Kit Part B (public portion only)
- **Files:** `src/app/(public)/partnerships/page.tsx`
- **Change:** new section `id="pricing"` after "Partnership models", with three cards and exactly these figures:
  - **Diagnostic + Placement:** $8 per student (program minimum $750), covering the adaptive diagnostic, domain-level gap analysis and placement recommendation for each student. Growth Reporting add-on: $1,500 per term, covering pre/post measurement with outcome reports for Title I and state tutoring program reporting.
  - **Cohort Coaching:** $1,295 per student per semester (2 sessions/week) · $1,795 per student per semester (3 sessions/week). Cohorts of 5–6, placement-matched; minimum 10 seats. Includes a dedicated program manager (30+ seats), monthly progress reports and an end-of-program outcome analysis.
  - **Platform Licensing:** $1,250 per location per month + $6 per active student per month. Includes the full curriculum, diagnostics, dashboards, parent-report automation, coach training and certification for up to 3 instructors per year (additional certifications $495), and monthly calibration reviews.
  - Section heading: "Partnership Pricing — Effective 2027–28 School Year" (Kit wording; owner flag: confirm it's intended that current-year pilots show no published price).
  - **Reference line:** `BENCH` may ship. The Kit's follow-on sentence "…at roughly half that cost per student" is **held on DP-6**.
  - **Excluded:** the Kit's internal "Pricing floor formula", the $22 coach rate, and any discount language. Never publish a per-seat discount.
- **Acceptance:** [ ] Rendered /partnerships contains `$8`, `$750`, `$1,500`, `$1,295`, `$1,795`, `$1,250`, `$6`, `$495` in the cards above · [ ] Contains `BENCH` verbatim if shipped · [ ] No "floor", "$22", "discount" text · [ ] `#pricing` anchor works · [ ] Mobile 375px: cards stack, no horizontal scroll.
- **Depends on:** — · **Effort:** M

### S1-08 · /compare: pricing framing and source check
- **Source:** Amendment A2
- **Files:** `src/app/(public)/compare/page.tsx`; new constant `COMPARE_PRICES_LAST_VERIFIED` (in the page or `src/lib/marketing-constants.ts`)
- **Change:** under the table, add "Typical published monthly rates; vary by location. Last verified: {date}." The date comes from the constant. The owner verifies the five competitor ranges (Kumon, Mathnasium, AoPS, RSM, Private Tutor) against current public listings and supplies the corrected ranges (if off by more than 20%) and the date.
- **Acceptance:** [ ] Framing line + date rendered · [ ] Date comes from one constant · [ ] MathPivot column still reads $379–$649 · [ ] Any changed range matches the owner's verification note (PR description lists each source).
- **Depends on:** owner input (verified ranges + date), due Dec 18 · **Effort:** S (code) + owner research · **Cut-line:** may move to Sprint 3.

### S1-09 · /coaches: certification standard instead of empty state
- **Source:** Amendment A4
- **Files:** `src/app/(public)/coaches/page.tsx`
- **Change:** replace the "will populate" empty state with three blocks built only from existing site copy:
  1. **The certification standard:** "All coaches complete MathPivot certification: pedagogy, curriculum, calibration, and monthly quality review." (existing /partnerships copy)
  2. **How matching works:** named coach; diagnostic-driven placement; cohort "typically 5 students, never more than 6"; "Coaches are matched during onboarding based on your student's current course, availability, and learning goals." (existing /coaches copy)
  3. **Forward line:** "Coach profiles are published here as coaches complete certification." + CTA "Become a MathPivot coach →" linking to `/careers`
  - Keep the existing "Book a 15-min consultation" CTA. No numbers unless the owner supplies real pipeline numbers.
- **Acceptance:** [ ] The "will populate" sentence is gone · [ ] All three blocks render · [ ] /careers link works · [ ] No digits on the page other than "15-min", "5" and "6".
- **Depends on:** — · **Effort:** S

### S1-10 · /how-it-works: redirect to the home page section
- **Source:** Dossier Part 11 #2 / Kit Part F (re-scoped; see audit P1)
- **Files:** `next.config.*` (`redirects()`)
- **Change:** `/how-it-works` → `/#how-it-works`, permanent. Don't touch middleware auth logic.
- **Acceptance:** [ ] `curl -sI https://<staging>/how-it-works` returns 308 with `location: /#how-it-works` · [ ] A logged-out browser lands on the home page section, not /login · [ ] Dashboard routes still require login (spot-check `/parent`, `/admin`).
- **Depends on:** — · **Effort:** S

---

## Batch A — structural (Winter fast-track), deploy Dec 10

### S1-11 · Clinic calendar config (single date source) + window-tagged waitlist capture
- **Source:** Directive §3; Calendar Parts 1, 3 and 5; Amendment A3
- **Files:** new `src/lib/clinic-calendar.ts`; `src/app/actions/leads.ts` (read; extend only if needed); new form component (e.g., `src/components/clinics/ClinicWaitlistForm.tsx`) modeled on the /summer waitlist form
- **Change:**
  1. `clinic-calendar.ts` exports a `CLINIC_WINDOWS` record keyed by slug. Sprint 1 contains only `winter-eoc-reset`: name, price `349`, credit `150`, creditWindowDays `60`, and sessions `[{id:"wave-1", label:"Wave 1", start:"2026-12-28", end:"2027-01-02", status:"open"}, {id:"wave-2", label:"Wave 2", start:"2027-01-03", end:"2027-01-08", status:"open"}]`, plus an optional `notice?: string`. Helpers: `nextSessionLabel(slug, now)` (returns upcoming open sessions formatted "December 28 – January 2"; when none are upcoming, returns `null` so pages show "Next session: [month]. Join the waitlist →" using a `nextMonthHint` field), plus `isUpcoming` reuse from `summer-season.ts` (import; don't modify the summer file this sprint).
  2. Status values `open | cancelled | closed`; a cancelled session isn't listed, and `notice` renders in the Next-session block (used by the S1-15 gate).
  3. Waitlist capture **without a DB migration this sprint:** submit through the existing lead action with `source: "website"` and `sourceDetail: "clinic_waitlist:winter-eoc-reset;wave:<id|any>;utm:<utm_campaign|none>"`. Fields: parent name, email, phone (optional), student grade, preferred wave (Wave 1 / Wave 2 / either), EOC retake date (optional text).
- **Acceptance:**
  - [ ] Changing a date in `clinic-calendar.ts` changes every rendered date on /winter-eoc-reset (and no date string for the winter waves appears anywhere else in `src/`: `grep -rn "December 28\|Dec 28\|2026-12-28" src` matches only `clinic-calendar.ts`).
  - [ ] Setting wave-1 `status: "cancelled"` + `notice` hides Wave 1 and shows the notice (unit test).
  - [ ] Unit tests for `nextSessionLabel` cover: upcoming, in progress, all past → null, cancelled.
  - [ ] A staging submission creates a `leads` row with the `sourceDetail` format above; `utm_campaign` from the URL is captured.
  - [ ] The /summer waitlist form and `summer_clinic_waitlist` leads are untouched.
- **Depends on:** — · **Effort:** M

### S1-12 · /winter-eoc-reset page (live Dec 10)
- **Source:** Calendar 4A (= Fixes Part 1) with Amendment A5; Calendar Part 3 template; Directive §3
- **Files:** new `src/app/(public)/winter-eoc-reset/page.tsx`; `src/middleware.ts` (**add `/winter-eoc-reset` to `PUBLIC_ROUTES` — nothing else in middleware**)
- **Copy:** Calendar 4A verbatim except:
  - "Continue into year-round coaching afterward and the full $349 is credited back." → "$150 credited toward year-round coaching when you enroll within 60 days."
  - The wave dates sentence is rendered from config: "Two waves to fit winter break: {Wave 1 label · dates} · {Wave 2 label · dates}. Retake timing varies by district — we'll confirm your window during placement."
  - The CTA "[Join the waitlist →]" opens or scrolls to the S1-11 form; add the line "Waitlist families get 48-hour early access."
  - Next-session block (Calendar Part 3 §5): "▶ Next session: {dates}. Join the waitlist → — waitlist families get 48-hour early access. Between sessions? Take the free diagnostic now and your results carry over." (diagnostic link = existing diagnostic route).
  - FAQ (4 items, Calendar Part 3 §7) with A5 credit wording: "$150 of your clinic fee is credited to year-round enrollment within 60 days."
  - "Also in the clinic calendar": link to /summer only this sprint (other pages arrive in Sprint 2).
  - **Excluded:** the "Operating notes (internal)" from the doc.
  - Basic metadata: title "Winter EOC Reset Clinic | MathPivot"; description taken from the page's first paragraph. (Full SEO in S3-04.)
- **Acceptance:**
  - [ ] Logged-out `GET /winter-eoc-reset` returns 200 (not a redirect to /login).
  - [ ] Rendered page contains "$349", "$150 credited toward year-round coaching when you enroll within 60 days", both wave date ranges from config, "48-hour early access".
  - [ ] No "fully credited", "full $349 is credited", "Operating notes" text.
  - [ ] No hardcoded wave dates in `page.tsx`.
  - [ ] Lighthouse mobile: Accessibility ≥ 90, Performance ≥ 80; one H1; form labels present.
  - [ ] Playwright e2e: page loads logged out, waitlist submit succeeds on staging.
- **Depends on:** S1-11 · **Effort:** M

### S1-13 · Reactivation emails 2A and 2B (send Dec 12, owner-triggered)
- **Source:** Fixes Part 2 (2A, 2B); Amendments A3, A5; Calendar Part 5 (Dec 1 row)
- **Files:** `src/lib/email/` (add templates following the `emailTemplates` pattern); new `scripts/send-reactivation.ts`
- **Copy:** 2A and 2B verbatim, except "$349 — and it's fully credited back if you continue into year-round coaching" / "fully credited toward year-round coaching" → "$349, with $150 credited toward year-round coaching when you enroll within 60 days." All links go to `/winter-eoc-reset?utm_source=email&utm_campaign=winter-reactivation-2a` (or `-2b`). The 2B program-segment variants in the doc's merge note aren't written. Ship a single 2B (flag).
- **Compliance footer (required):** "Don't want these emails? Reply 'unsubscribe' and we'll remove you." + the owner-supplied **postal mailing address**. The script reads a suppression list (`scripts/data/email-suppression.txt`, one email per line, gitignored).
- **Script behavior:** default `--dry-run` prints segment counts and 5 sample recipients (masked) and sends nothing. `--send --segment=2a|2b` sends in batches through the existing `sendEmail`, logs results, never sends twice to the same email (writes a sent log). Segments: **2A** = leads with source `summer_clinic_waitlist`; **2B** = free-diagnostic takers (inspect `leads` source `free_diagnostic` and/or diagnostic tables) not converted to a paying parent. Dedupe by lowercase email; exclude suppressed; exclude anyone in both segments from 2B.
- **Acceptance:** [ ] Dry run prints counts with zero sends · [ ] A test send to the owner's address renders correctly in Gmail (desktop + mobile) · [ ] Footer has the unsubscribe line + postal address · [ ] No "fully credited" text · [ ] Running `--send` twice sends 0 the second time.
- **Owner action:** approve the final rendered emails, then run `--send` on **Dec 12**. Claude Code never runs `--send`.
- **Depends on:** S1-12 live · owner postal address · **Effort:** M

### S1-14 · Clinic → year-round conversion report
- **Source:** Amendments A3, A5
- **Files:** new `scripts/clinic-conversion-report.ts` (read-only)
- **Change:** for each clinic lead (`sourceDetail` starts with `clinic_waitlist:`), output window, wave, credit offered (from `clinic-calendar.ts`), and whether the same email became a paying parent within 60 days of the session end (use whatever subscription/parent tables the repo has; document the join). Output a CSV with one summary row per window and credit amount: leads, clinic enrollees (if recorded), conversions, rate.
- **Acceptance:** [ ] Runs read-only against staging · [ ] Writes nothing to the DB · [ ] README block in the script explains the conversion definition.
- **Depends on:** S1-11 · **Effort:** M

### S1-15 · Dec 19 go/no-go gate (ops runbook)
- **Source:** Amendment A3
- **Files:** `docs/runbooks/winter-gate.md` (new, in the repo's `docs/`)
- **Change:** a runbook covering: count confirmed Wave 1 seats; if fewer than 10, set wave-1 `status:"cancelled"` and `notice:"Added seats available in Wave 2."` in `clinic-calendar.ts`, deploy, send personal roll-over notes (owner writes them), and close Wave 1 enrollment Dec 22 / Wave 2 Dec 29.
- **Acceptance:** [ ] Runbook exists · [ ] Config flip tested on staging (S1-11 test covers rendering).
- **Depends on:** S1-11, S1-12 · **Effort:** S (owner runs the gate)

---

## Sprint 1 totals
15 tickets · S: 10 · M: 5 · ≈ 14 h · Blocked items: S1-06/S1-07 comparison clause (DP-6), S1-08 owner price verification, S1-13 owner postal address.
