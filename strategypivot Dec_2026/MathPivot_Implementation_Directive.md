# MATHPIVOT IMPLEMENTATION DIRECTIVE
**Status:** Binding standing orders for all planning and implementation sessions.
**Supersedes:** any conflicting wording found in strategy documents or on the live site.
**Owner approval required to change anything below.**
**Errata 2026-12-08 (binding):** Section 1 corrected — "highest share ever recorded" (was "lowest"); "<2%" string removed; homeschool stat strings added.

## 1. APPROVED FACTUAL CLAIMS (use verbatim, nothing else)
These are the ONLY statistic strings permitted anywhere on the site:
- "72% of 8th graders scored below NAEP Proficient in math (NAEP 2024) — and 39% scored below NAEP Basic, the highest share ever recorded."
- "Only 43% of public schools offered tutoring by June 2025, and just 8% of students received the frequent, small-group tutoring the research supports (NCES School Pulse Panel)."
- "Fewer than 1 in 10 students receives the kind of tutoring research supports."
- Homeschool page: "Homeschooling is the fastest-growing form of K-12 education — up roughly 5% a year (Johns Hopkins Homeschool Research Lab, 2025)." Do NOT use "math is the #1 outsourced subject" or "$200–$800/year" — both unsourced.
- Tutoring market line: "Families spend billions on tutoring every year." (Never a dollar figure unless sourced.)
- Research framing: "a research-aligned model: trained coaches, structured curriculum, and frequent sessions." (Never "research-optimal.")
- Funding language: "Title I and state tutoring program reporting." (Never "ESSER" — the fund expired March 30, 2026.)
FORBIDDEN: "73%", "49% drop", "$6.8 billion", "research-optimal", any "ESSER" reference, "<2%" or "less than 2%" student-receipt claims, "lowest share ever recorded" (it is the HIGHEST).

## 2. PRICING & NUMBERS CONSISTENCY (one source of truth)
- Consumer tiers: Foundation $379/mo, Acceleration $549/mo, Advanced $649/mo; quarterly prepay −10% ($1,023.30 / $1,482.30 / $1,752.30). Range cited as "$379–$649" everywhere.
- Cohorts: "typically 5 students, never more than 6."
- Coach earnings (single sitewide standard, DECIDED Dec 8):
  - Homepage: "Earn up to ~$5,000/month with a full student portfolio."
  - /careers: "Up to ~$5,000/month at full capacity — a portfolio of 12–15 students across our three programs. Per-session compensation details are shared during the application process."
  - Portfolio range: 3–15 students on every page. No other dollar figure or range for coach earnings may appear.
- Institutional pricing (publish on /partnerships):
  - Diagnostic + Placement: $8/student (min $750/program); Growth Reporting add-on $1,500/term
  - Cohort Coaching: $1,295/student/semester (2×/wk) · $1,795 (3×/wk); min 10 seats
  - Platform Licensing: $1,250/location/mo + $6/student/mo; includes 3 instructor certifications/yr
  - Volume discounts apply to setup/reporting fees only — never per-seat price (bands are floor-adjacent at the $22 institutional coach rate).
  - Placement: full bands on /partnerships; one summary line on /for/schools ("Programs start at $1,295 per student per semester — roughly half the cost of daily one-on-one tutoring programs. See partnership pricing →").

## 3. CLINIC CALENDAR (evergreen architecture, DECIDED Dec 8)
- Four permanent windows: Summer Readiness (late June–July, $249–549), Winter EOC Reset (Dec 28–Jan 8, $349), Spring Test Sprint (spring break, $349–449), Competition Intensives (Nov + Jan weekends, $549–799).
- Pages NEVER come down. Each page's only dynamic element is the "Next session" block, driven from ONE config value — never hardcoded dates in page copy.
- Every clinic page: always-open waitlist CTA ("48-hour early access"), credit mechanic ($75–150 credited to year-round coaching; intensives excluded), cross-links to the other three windows + /clinics hub.
- Credit expiry: 60 days. Do not extend.
- /summer URL is preserved (existing waitlist + SEO). New pages: /winter-eoc-reset, /spring-test-sprint, /competition-intensives, /clinics.

## 4. DO-NOT-TOUCH LIST (regression guards)
- Payment flows and Stripe statement descriptor (MPINGO*MATHPIVOT)
- COPPA/FERPA language and Privacy/Terms pages
- The free diagnostic flow and grade-picker URLs
- Existing page URLs (no renames without 301s)
- The four source strategy documents (read-only)

## 5. WORKING RULES
- Facts: never invent statistics, prices, or claims. If a needed string isn't in Section 1, stop and ask.
- Conflicts between strategy docs: this directive wins; if the directive is silent, ask the owner — do not guess.
- The PM challenge process WORKS: if a document string is factually wrong, flag it rather than implement it (see Errata — two errors were caught this way on Dec 8).
- Stack: inspect the repo before assuming framework/CMS; if the stack can't support a requirement (e.g., config-driven date blocks), flag as a decision point — never silently work around.
- Scope: implement tickets exactly as written; no drive-by edits. Anything suspicious gets flagged, not "fixed."
- Every change ships behind the QC gates in the sprint framework (content gate = Section 1 strings only).

## DECISION LOG
- 2026-12-08: Coach earnings standardized per Section 2 (option 2 adjudicated: $5,000/mo requires 12–15 students at $26–30/session).
- 2026-12-08: Four-window evergreen clinic calendar adopted; pages never unpublished.
- 2026-12-08: Institutional pricing bands approved for publication (Section 2); full bands on /partnerships, summary line on /for/schools; no per-seat discounts.
- 2026-12-08 ERRATA: Section 1 corrected — "highest" not "lowest"; "<2%" claim removed (verified figure is 8% high-dosage receipt); homeschool page limited to the attributed 4.9% growth stat.
