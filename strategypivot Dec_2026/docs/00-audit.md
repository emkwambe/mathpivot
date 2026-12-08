# 00 — Audit: required changes vs. live site and repo

**Date:** 2026-12-08 · **PM:** Claude · **Implementer:** Claude Code (terminal)
**Inputs read:** MathPivot_Implementation_Directive.md (binding), MathPivot_Winter_Clinic_and_B2B_Fixes.md, MathPivot_Execution_Kit.md, MathPivot_Clinic_Calendar_Pages.md, MathPivot_Strategy_Dossier.md (context only).
**Live crawl:** https://www.mathpivot.com — /, /partnerships, /for/schools, /for/homeschool, /compare, /careers, /about, /coaches, /summer, /how-it-works, /winter (2026-12-08, built-in browser).
**Repo inspected:** `C:\Users\HP\Documents\mathpivot` — Next.js 16 (App Router), Supabase, Stripe, Resend, Sentry, Playwright + Jest. Working branch at audit time: `claude/stabilize-mathtutoros-ZLnOZ` (last commit 2026-11-24).

Precedence: **Directive > owner decisions of 2026-12-08 (see `directive-amendments-2026-12-08.md`) > Fixes / Kit / Calendar docs > Dossier.**

---

## 1. Change table

Status key: **Done** · **Partial** · **Not started** · **Blocked** (waiting on an owner decision or input)

### Credibility copy (Directive §1)

| # | Change | Source | Live / repo location | Status |
|---|---|---|---|---|
| C1 | "73% of 8th graders below proficient" → approved NAEP string | Directive §1; Fixes 3A/3C | /partnerships (`src/app/(public)/partnerships/page.tsx:161`), /for/schools (`src/lib/persona-landing-content.ts:247`) | Not started |
| C2 | "49% drop in school tutoring since ESSER" → approved NCES string | Directive §1; Fixes 3A/3C | /partnerships (`page.tsx:173-175`), /for/schools (`persona-landing-content.ts:246`) | Not started |
| C3 | "<2% / Less than 2%" → "Fewer than 1 in 10…" | Directive §1 (errata) | /partnerships stat card, /for/schools (`persona-landing-content.ts:248`) | Not started |
| C4 | "Research-optimal" → approved research framing | Directive §1; Fixes 3B | /partnerships (`page.tsx:75`), /for/schools quote (`persona-landing-content.ts:286`) | Not started |
| C5 | "Title I and ESSER reporting" → "Title I and state tutoring program reporting" | Directive §1; Fixes 3B/3C | /partnerships (`page.tsx:80`), /for/schools (`persona-landing-content.ts:273`) | Not started |
| C6 | "$6.8 billion" → "Families spend billions on tutoring every year." | Directive §1; Fixes 3D | Home (`src/app/landing-page-client.tsx:485`), /about (`src/app/(public)/about/page.tsx:59`) | Not started |
| C7 | Homeschool stats: remove "math is the #1 outsourced subject" and "$200–$800/year"; use the approved Johns Hopkins string | Directive §1 (errata) | /for/homeschool (`persona-landing-content.ts`, homeschool persona) | Not started |
| C8 | Benchmark line "Daily 1:1 high-impact tutoring programs cost $2,500–$4,000 per student per year (San Diego County Office of Education)." added to the approved strings | Owner decision 2026-12-08 (A1) | Used in /partnerships pricing block | Not started (Directive amendment pending; see §3) |

### Numbers consistency (Directive §2)

| # | Change | Source | Live / repo location | Status |
|---|---|---|---|---|
| N1 | Consumer price range $379–$649 everywhere | Directive §2 | /compare shows $379–$649 | **Done** (verify only) |
| N2 | Coach earnings: home "Earn up to ~$5,000/month with a full student portfolio"; careers string per Directive; portfolio 3–15 | Directive §2 | Home `landing-page-client.tsx:976` ($5,000 ✓ wording differs) and `:1016` (3-15 ✓); /careers `careers/page.tsx:64,159` (**~$7,000** ✗), `:113` (**3-8** ✗); /share `share/page.tsx:66` ($5,000, wording differs) | Partial |
| N3 | Institutional pricing bands (full block) on /partnerships | Directive §2; Kit Part B | /partnerships has models with no prices | Not started |
| N4 | /for/schools summary line replaces "Custom pricing" | Directive §2 | `persona-landing-content.ts:279` | Not started |
| N5 | /compare: framing line "Typical published monthly rates; vary by location." + "last verified" date + source-check of the five competitor ranges (correct if off by >20%) | Owner decision 2026-12-08 (A2) | /compare table | Not started |

### Pages and structure

| # | Change | Source | Live / repo location | Status |
|---|---|---|---|---|
| P1 | "Un-gate How It Works" | Dossier Part 11 #2; Kit Part F | **No /how-it-works route exists.** Home nav uses `#how-it-works` (works). Direct hits on /how-it-works go to /login because middleware redirects every non-allowlisted path. | Not started. Re-scoped: redirect /how-it-works → `/#how-it-works`. |
| P2 | Coaches page: certification standard + matching process + forward line + careers CTA, no numbers | Owner decision 2026-12-08 (A4) | `src/app/(public)/coaches/page.tsx:75` (empty state) | Not started |
| P3 | /winter-eoc-reset (fast-tracked, live by **Dec 10**) | Calendar 4A; Fixes Part 1; Directive §3; owner decision A3 | /winter → login redirect today (route does not exist) | Not started |
| P4 | Single "next session" config source | Directive §3 | `src/lib/summer-season.ts` already holds summer dates | Partial (summer only) |
| P5 | Master waitlist with window tags | Calendar Part 5; Directive §3 | `leads` table, `lead_source` enum includes `summer_clinic_waitlist` only | Not started |
| P6 | /clinics hub + nav + footer | Calendar Part 2 | — | Not started |
| P7 | /summer → evergreen next-session block + calendar footer (URL preserved) | Calendar 4C; Directive §3 | /summer shows "Next season dates to be announced" | Partial (TBA reset done; evergreen block not started) |
| P8 | /spring-test-sprint | Calendar 4B | — | Not started |
| P9 | /competition-intensives | Calendar 4D | — | **Blocked** by DP-2 |
| P10 | /for/homeschool page | — | Live | **Done** (verify only; C7 still applies) |
| P11 | Homepage rebuild, Privacy/Terms, /summer "dates TBA" | — | Live | **Done** (verify only) |

### Funnel and measurement

| # | Change | Source | Status |
|---|---|---|---|
| F1 | Reactivation emails 2A (summer waitlist) and 2B (diagnostic-takers), credit corrected to $150, sent **Dec 12** | Fixes Part 2; owner decisions A3/A5 | Not started |
| F2 | Clinic→year-round conversion within 60 days, by credit offer | Owner decisions A3/A5 | Not started |
| F3 | Chaining email calendar (8 future sends: Nov 1, Jan 5, Jan 20, Mar 1, Apr 1, May 15, Jul 15, Sep 1). The Dec 1 send is covered by F1. | Calendar Part 5 | Not started. Copy: **Blocked** by DP-4 |
| F4 | SEO metadata + structured data for new pages | Brief | Not started |
| F5 | Analytics events | Brief | Not started. No analytics vendor in the repo (Sentry only). PM decision: lead-level attribution via `leads.source` / `source_detail` + UTM capture, no new vendor. |
| F6 | Co-op pricing block on /for/homeschool | Kit Part C | **Blocked** by DP-1 |

---

## 2. Conflicts between documents (all flagged; resolution shown)

| # | Conflict | Resolution |
|---|---|---|
| X1 | NAEP string "lowest share ever recorded" (Fixes 3A, Kit A) vs fact (highest) | Directive errata: **highest**. |
| X2 | "<2%" kept in Fixes 3A | Directive errata: removed. Use "Fewer than 1 in 10…". |
| X3 | Institutional cohort price: Dossier $350–700/seat/semester vs Kit $1,295/$1,795 | Directive §2: Kit bands. Dossier range superseded. No per-seat discounts. |
| X4 | Licensing price: Dossier $1,000–2,000 + $10/student vs Kit $1,250 + $6 | Directive §2: Kit. |
| X5 | Coach earnings: home $5,000 / careers ~$7,000; portfolio 3–15 vs 3–8; Fixes 3E 3–12 vs 12–15 | Directive §2: ~$5,000, 12–15 at full capacity, 3–15 range. |
| X6 | Winter credit: Fixes/Calendar "full $349 credited"; Calendar FAQ "full clinic fee" vs Directive $75–150 | Owner A5: **$150** on winter; FAQ uses "$X of your clinic fee" per window. |
| X7 | Benchmark line ($2,500–$4,000) is a statistic not in Directive §1 | Owner A1: added to §1. Gate scope narrowed (A2). |
| X8 | Kit Part C homeschool price $429/mo (3×/wk) and $349 founding rate vs Directive consumer tiers | Not implemented. Directive §2 tiers stand; Kit Part C prices not used. |
| X9 | Kit Part C "Serving families in all 50 states" vs a 2-state pilot | Not implemented (no ticket uses that line). |
| X10 | Calendar hub "Rising grades 6–11" (summer) vs /summer form grades 5–11 | Hub copy used as written; summer form unchanged (regression watch). **Flag only.** |
| X11 | Calendar 4D: AMC 10/12 "(November + February)" vs Directive "Nov + Jan weekends" and recent AMC practice (AMC 10/12 held in November) | **DP-2**: owner must confirm the dates claim. |
| X12 | /about "Advanced (2–3x/week)" vs pricing "3 sessions/week + monthly one-to-one" | **DP-3**: flag only; no ticket. |
| X13 | /about "Exportable documents that meet state compliance requirements" (overclaim) vs Kit's safer "supports common portfolio-evaluation requirements" | **DP-3**: flag only; no ticket. |
| X14 | Approved winter copy says "named certified coach"; the certified bench is thin | Owner A3: founder delivers if the bench isn't ready. Copy stays as written. |
| X15 | Approved winter copy has "Limited seats per wave" (repo commit `1a2e589` earlier removed scarcity copy) | Owner-approved copy (Directive §3 points to it). It's a true statement (cohorts capped at 6). Ship as written. |

---

## 3. Open decision points (owner: claims / pricing / brand)

| ID | Question | Blocks |
|---|---|---|
| DP-1 | Co-op pricing: Kit Part C says "4+ families enroll together and each saves 15%". Approve 15% on the Directive tiers ($379/$549/$649)? | S3-08 |
| DP-2 | Competition Intensives: confirm AMC timing wording and dates. Calendar 4D says "AMC 10/12 (November + February)". | S2-06 |
| DP-3 | /about: fix "2–3x/week" and "meet state compliance requirements"? (Flag only; no ticket until decided.) | — |
| DP-4 | Copy for the 8 chaining emails doesn't exist in any doc. Claude Code may draft from approved page copy only; owner approves each before sending. Confirm. | S3-01 copy, all sends |
| DP-6 | **Claims check on "roughly half the cost of daily one-on-one tutoring programs"** (Directive §2 /for/schools line; Kit Part B reference sentence). $1,295 is a per-semester price. A full school year of Cohort Coaching costs $2,590 (2×/wk) or $3,590 (3×/wk) against the `BENCH` range of $2,500–$4,000 per year, which is about the same, not half. "Half" holds only when comparing one semester with a full year. Owner must approve replacement wording or drop the clause. Until then, the bands and `BENCH` ship and the clause is held. | Clause in S1-06, S1-07 |
| DP-5 | Directive amendments A1–A5 (owner decisions 2026-12-08) need pasting into the Directive. Until then, Claude Code reads `docs/directive-amendments-2026-12-08.md` as owner-approved. | — |

## 4. Observations (flag only, out of scope)

- Middleware redirects **every** non-allowlisted path to /login (that's why /winter and /how-it-works show the sign-in page). Every new public route **must** be added to `PUBLIC_ROUTES`. A real 404 for unknown public paths is out of scope.
- The strategy folder sits **untracked inside the repo** (`git status: ?? "strategypivot Dec_2026/"`) and contains `Claude Setup.exe` (7.9 MB). Don't commit that folder by accident. Add it to `.gitignore` or move it.
- The working branch is `claude/stabilize-mathtutoros-ZLnOZ`. Owner must confirm which branch Vercel deploys to production from before Sprint 1.
