# MATHPIVOT DELIVERY-READINESS DIRECTIVE (Directive 2)

**Status:** Proposed 2026-12-09. Binding once the owner commits it to the repo.
**Scope:** *When* work happens and *what must exist before teaching starts.* It re-sequences `docs/sprint-plan.md`, MP-M1 Sprint 2, and the Phase 2 plan (`docs/PHASE-2-LIVEBOARD-AND-COACH-PAGES.md`).
**Does not change:** any approved claim, price, number, or copy. Those stay governed by the Implementation Directive and amendments A–C.

**Precedence**
- Content, claims, prices, numbers: Implementation Directive > amendments C > B > A > this directive.
- Sequencing, freeze rules, delivery readiness: **this directive** > `sprint-plan.md` > MP-M1 master plan > Phase 2 plan.

**Owner approval is required to change anything below.** PM decides scheduling tradeoffs inside these rules, using expected value per founder-hour (escalation rule, 2026-12-08).

---

## 1. Why this directive exists

The founder is the development team **and** the teaching team. From Dec 28, the Winter clinic takes 3 coaching hours a day, Monday–Saturday, plus preparation and parent communication. After the clinic, every family that converts to year-round coaching adds recurring teaching hours. Development capacity therefore falls as the business succeeds.

Planned work totals roughly 140–170 hours (Sprints 1–3, MP-M1 Sprint 2, Liveboard v1, coach pages v1). It cannot all be done before teaching starts, and some of it should not be.

## 2. The three rules

1. **Finish what teaching depends on, before teaching starts.** If a clinic family would hit it, see it, or be promised it during or right after the clinic, it ships by **Sat Dec 26**.
2. **Defer what teaching should shape.** Liveboard and coach pages are designed after real teaching, not before.
3. **Protect the teaching window.** Code freeze **Sat Dec 26 – Sat Jan 9**. Emergency fixes only.

## 3. Calendar

| Phase | Dates | Mode |
|---|---|---|
| **A. Ready to teach** | Wed Dec 9 – Sat Dec 26 | Build only what §4 lists |
| **Freeze** | Sat Dec 26 – Sat Jan 9 | Teach. Emergency fixes only (§5) |
| **B. Learn and build** | Mon Jan 11 onward | Re-sequenced backlog (§6), capacity-limited (§7) |

Fixed dates carried in from amendments A and C: Dec 10 page live · Dec 12 reactivation send · Dec 19 gate · Wave 1 Mon Dec 28 – Sat Jan 2 · Wave 2 Mon Jan 4 – Sat Jan 9.

---

## 4. Phase A — required before Dec 26

### 4.1 Development tickets (PM + Claude Code)

| ID | Work | Source | Effort | Due |
|---|---|---|---|---|
| — | **Sprint 1, all 15 tickets**, unchanged scope. S1-11 uses the batch C wave dates (Wave 2 = 2027-01-04 → 2027-01-09). | `docs/s1-tickets.md` + amendments A–C | ~14 h | Per sprint plan; Batch A Dec 10 |
| **R-01** | **Student account at subscription checkout.** Webhook provisions the student user and sets `program_subscriptions.student_user_id`; backfill script for existing rows (dry-run default; owner runs it). Auth user created via the Admin API in TypeScript; SQL only links profile and family. | MP-M1 S2 Tasks 1–3, as amended (`docs/SPRINT-MP-M1-AMENDMENTS-v1.md`) | 6–8 h | Dec 22 |
| **R-02** | **Coach role lockdown.** Remove "Coach" from public signup; server rejects `role=tutor`; tutor role granted only at coach-invitation acceptance; student-facing coach actions require `activated = true`. | MP-M1 S2 Tasks 4–7, as amended | 3–4 h | Dec 22 |
| **R-03** | **Hide the third-party whiteboard.** Remove the "Whiteboards" coach nav entry (`DashboardLayout.tsx`, `href: "/tutor/whiteboards"`) and the whiteboard tab on the coach session page (`tutor/sessions/[sessionId]/page.tsx`, `<SessionWhiteboard>`). Do not delete the components; Liveboard replaces them. | Phase 2 plan §1 | ≤ 1 h | Dec 15 |
| **R-04** | **Clinic mastery report v0** — a one-page template (`docs/templates/clinic-mastery-report.md` plus a print-friendly version) the coach fills per student. Fields in §4.3. No code generation in v0. | This directive | 2 h | Dec 22 |
| **R-05** | **Post-clinic email template** — sends the mastery report and the family's credit code. Copy only from approved strings; credit wording exactly per amendment A5. Dry-run send script, extending S1-13's pattern. Compliance footer per batch B. | This directive; A5; B1 | 2–3 h | Dec 22 |
| **R-06** | **Clinic delivery runbook** — `docs/runbooks/winter-clinic-delivery.md`: daily checklist (open Zoom, admit from waiting room, attendance log, absence follow-up), how to log a missed day, where reports and notes are saved, freeze-period emergency procedure (§5), and the "Liveboard wishlist" note (§6.3). | This directive | 1–2 h | Dec 22 |

**Phase A development total: about 28–32 hours.** R-01 and R-02 are placed inside Phase A because clinic families can enrol in year-round coaching from the day they pay, and the founder must not be debugging account provisioning between coaching meetings.

**Cut-line if Phase A runs short (PM call):** S1-08 (/compare source check) → Phase B first. Then S1-14 (conversion report) → Phase B. R-01, R-02, R-03, R-04 and R-05 never move.

### 4.2 Owner tasks (not code)

| Task | Due | Notes |
|---|---|---|
| Stripe payment link: $349 one-off, 3 custom fields per batch C | Dec 10 | Give URL to PM for S1-12 |
| Zoom Pro (mathpivot@mpingo.ai) + 6 recurring meetings | Dec 18 | Waiting room on; screen share host-only; cloud recording off |
| Stripe coupon "Winter clinic credit": $150 off, applies once | Dec 22 | Subscription checkout already allows promotion codes (`allow_promotion_codes: true`) |
| One promotion code per enrolled family: max 1 redemption, expiry **Wed Mar 3** (Wave 1) / **Wed Mar 10** (Wave 2) | At enrolment | 60 days after each wave's last day. Do not extend (Directive §3). |
| Confirm the Desmos API key (`src/lib/desmos/index.ts:229`) or apply for a production key | Dec 22 | Likely Desmos's public demo key |
| Lesson preparation: 6 days of Algebra 1 EOC material, released-style items for Day 6 | Dec 24 | The largest Phase A time cost; not development |
| Send confirmation emails (template already drafted) | On each enrolment | Six versions, one per cohort |
| Run the Dec 19 gate (S1-15 runbook + batch C per-cohort rule) | Dec 19 | |

### 4.3 Mastery report v0 — required content

One page per student. Every field is something the coach measured; nothing predicted.

1. Student first name, grade, wave, cohort time.
2. **Day 1 diagnostic:** level by Algebra 1 domain (linear functions, systems, quadratics, exponentials, and any other domain the diagnostic reports).
3. **Day 6 rehearsal:** result by the same domains.
4. **What changed:** domains that moved, in plain words.
5. **Still to work on:** up to three domains, highest point value first.
6. **Recommended next step:** one sentence naming a year-round track (Foundation, Acceleration or Advanced) and why.
7. Coach name and date.

**Rules:** no predicted EOC scores, no pass/fail predictions, no comparison to other students, no statistics outside the approved strings. Shared only with that student's parent/guardian.

### 4.4 Ready-to-teach check (Sat Dec 26, go/no-go)

Owner and PM confirm each item. Any "no" on items 1–6 is fixed before freeze or escalated to the owner.

1. A test purchase through the Winter payment link succeeds and the confirmation email is sent.
2. A test year-round enrolment produces a `program_subscriptions` row with a non-null `student_user_id` (R-01).
3. Public signup offers no "Coach" option; a forged `role=tutor` request is rejected (R-02).
4. No coach-facing page loads `mathwhiteboard.com` (R-03).
5. All 6 Zoom links open from a Chromebook browser and an iPad.
6. The free diagnostic works end to end for a test student.
7. Mastery report template, post-clinic email, credit coupon and runbook exist.
8. Production commit tagged `pre-freeze-2026-12-26`; rollback ("Promote" previous Vercel deployment) rehearsed once.

---

## 5. Freeze rules (Dec 26 – Jan 9)

**Allowed (emergency only):**
- Payments failing or charging wrong amounts.
- Exposure of personal data.
- Site down, or a clinic family unable to join, pay, or take the diagnostic.
- Config-only edits to `src/lib/clinic-calendar.ts` (cohort merges, enrolment closing, notices).

**Not allowed:** new features, copy changes, refactors, dependency updates, database migrations, Sprint 2 work, Liveboard work.

**Procedure for an allowed fix:** smallest possible change · type check and unit tests pass · deploy · verify live within 30 minutes · one-line entry in the runbook's incident log. If unsure whether something qualifies, it doesn't — write it down for Jan 11.

---

## 6. Phase B — re-sequenced backlog (from Mon Jan 11)

### 6.1 Order

| Block | Dates | Work | Why here |
|---|---|---|---|
| B1 | Jan 11 – Jan 24 | Sprint 2 committed tickets (calendar config, window template, hub, /summer block, master waitlist, winter page on template) **plus S2-05 /spring-test-sprint** | Spring page must exist before the spring announcement |
| B2 | Jan 25 – Feb 1 | S3-01, S3-02, S3-03 (chaining email templates, segments, send script); S1-08 / S1-14 if they were cut | Needed for the moved spring send |
| B3 | Feb 2 onward | **Liveboard v1** (Phase 2 plan, Track L), shaped by the clinic wishlist | Target: ready before the Spring Test Sprint clinic |
| B4 | Interleaved with B3 | Remaining Sprint 3 (S3-04 SEO, S3-05 structured data, S3-06 sitemap/robots, S3-07 attribution, S3-08 co-op if DP-1 ruled, S3-09); MP-M1 S1.5 framework hygiene; mastery report v1 (generated from diagnostic data) | Low-risk, fills gaps between Liveboard milestones |
| B5 | After the first coach is activated | **Coach landing pages v1** (Phase 2 plan, Track C) | Launch gate requires a real activated coach |

### 6.2 Send-date changes (scheduling; PM authority)

- **AMC 8 Intensive send (Jan 5): skipped this cycle.** Falls inside the freeze; S2-06 is also blocked on DP-2.
- **Spring Test Sprint announcement: moves from Jan 20 to Tue Feb 2.** The Mar 1 "last seats" send is unchanged.
- All later chaining-calendar sends (Apr 1, May 15, Jul 15, Sep 1) unchanged.

### 6.3 What the clinic must feed into Phase B

During the clinic the coach keeps a short daily note in the runbook:
- **Liveboard wishlist:** what the board needed to do and couldn't.
- **Friction log:** anything that slowed a family down (joining, paying, diagnostic, email).
- **Conversion signals:** which families asked about year-round coaching.

The PM reviews these notes on Jan 11 before finalizing Liveboard v1 scope. A wishlist item that contradicts the Phase 2 plan's safeguarding rules (§2.4) is not adopted.

---

## 7. Capacity rule

Development hours are planned from teaching load, not assumed.

| Active year-round cohorts | Teaching + prep + parent communication (approx.) | Development budget per 2-week sprint |
|---|---|---|
| 0 | 0 h/week | ~15 h |
| 1–2 | 4–9 h/week | ~10 h |
| 3 (founder's cap) | 12–14 h/week | ~5 h |

Assumption: each year-round cohort costs about 4–4.5 founder-hours a week (2–3 meetings, preparation, parent updates). Revisit with real clinic data on Jan 11.

**Consequence:** at full founder teaching capacity, Liveboard v1 (48–70 h) takes most of a semester. **Activating a second certified coach is the largest lever on development speed** — it moves cohorts off the founder's calendar. The PM flags the owner whenever the budget falls below 10 h per sprint.

---

## 8. Decision log

- **2026-12-09:** Delivery-readiness sequencing adopted (proposed): Phase A ready-to-teach by Dec 26; code freeze Dec 26 – Jan 9; Phase B from Jan 11.
- **2026-12-09:** MP-M1 Sprint 2 student provisioning and coach-role lockdown pulled into Phase A as R-01 / R-02.
- **2026-12-09:** Clinic mastery report delivered manually (v0) for the Winter clinic; generated version (v1) in Phase B.
- **2026-12-09:** $150 clinic credit delivered as one Stripe promotion code per family, single use, expiring 60 days after the wave ends.
- **2026-12-09:** Spring announcement send moved Jan 20 → Feb 2; AMC 8 send skipped this cycle.
- **2026-12-09:** Liveboard v1 starts Feb 2, after real teaching; coach pages wait for the first activated coach.

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01Qjoh5TNLXgQyXHU7KQUouF
