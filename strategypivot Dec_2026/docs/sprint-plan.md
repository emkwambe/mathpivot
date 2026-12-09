# Sprint plan — MathPivot strategic pivot implementation

**Capacity assumption:** one developer (the owner), part-time, using Claude Code. Planning budget is about **15 focused hours per sprint**. The owner also runs the business and, from Dec 28, may be delivering Winter clinic cohorts.
**Ordering inside each sprint:** reversible content changes → structural/URL changes → ops. The one exception is the Winter fast-track (S1-11/S1-12), which has a hard date.

| Sprint | Dates | Theme | Tickets | Est. effort |
|---|---|---|---|---|
| 1 | Tue Dec 8 – Mon Dec 21 | Credibility, quick wins, **Winter fast-track** | 15 | ~14 h |
| 2 | Tue Dec 22 – Mon Jan 4 | Evergreen clinic calendar | 8 (6 committed + 2 stretch) | ~10 h committed |
| 3 | Tue Jan 5 – Mon Jan 18 | Funnel and measurement | 9 | ~13 h |

Effort scale: **S** ≤ 1 h · **M** 1–3 h · **L** 3–6 h (Claude Code time plus owner review).

---

## Sprint 1 — Credibility, quick wins, Winter fast-track (Dec 8 – Dec 21)

**Goal:** every public claim matches the Directive; B2B pricing is published; /winter-eoc-reset sells Waves 1 and 2.

| Day | Milestone |
|---|---|
| Dec 8–9 | S1-01…S1-10 (content and copy; mostly S) → staging review |
| **Dec 10** | **Deploy batch A:** content tickets + /winter-eoc-reset (S1-11, S1-12) live |
| Dec 11 | S1-13 email templates + dry run; owner approves final copy |
| **Dec 12** | **Owner sends** reactivation emails 2A/2B |
| Dec 14–18 | S1-14 conversion report; S1-08 /compare source check (owner verifies prices) |
| **Dec 19** | **Go/no-go gate (S1-15):** Wave 1 needs ≥10 confirmed seats, or roll to Wave 2 (config flip) |
| Dec 21 | Sprint 1 close: launch checklist, live verification |

**Cut-line:** none needed (~14 h). If time runs short, S1-08 (/compare source check) moves to Sprint 3. It's the only ticket with no deadline and no claims risk beyond the framing line.

## Sprint 2 — Evergreen clinic calendar (Dec 22 – Jan 4)

**Capacity risk:** this sprint spans the holidays **and** the Winter clinic delivery window (Dec 28 – Jan 8). Expect about 10 hours, not 15.

| Priority | Tickets |
|---|---|
| Committed (above the cut-line) | S2-01 calendar config generalized · S2-02 window-page template · S2-03 /clinics hub + nav/footer · S2-04 /summer evergreen block · S2-07 master waitlist tagging · S2-08 /winter-eoc-reset moved onto the template |
| **Stretch (below the cut-line)** | S2-05 /spring-test-sprint (needed by **Jan 20** for the spring announcement email, so it can slip to Sprint 3 week 1) · S2-06 /competition-intensives (blocked by DP-2; if it misses Jan 5, the Jan 5 AMC 8 send is skipped this cycle) |

PM tradeoff call (expected value per founder-hour): the hub, summer and waitlist work feed every future window. Spring has a later deadline. Competition has the smallest audience and an open claims question.

## Sprint 3 — Funnel and measurement (Jan 5 – Jan 18)

| Week | Tickets |
|---|---|
| Jan 5–11 | Spill-over S2-05 if needed · S3-04 SEO metadata · S3-05 structured data · S3-06 sitemap/robots · S3-07 UTM/attribution |
| Jan 12–18 | S3-01 chaining email templates (copy: DP-4) · S3-02 audience segments · S3-03 send runbook + dry-run script · S3-08 co-op block (DP-1) · S3-09 clinic conversion report extended to all windows |

**Date-driven:** the **Jan 20** Spring Sprint announcement needs S2-05 + S3-01/02/03 done by Jan 18.
**Cut-line:** S3-08 (co-op block) drops if DP-1 isn't decided by Jan 12. S3-05 (structured data) is the next to drop.

---

## Moved or re-scoped from the brief (PM calls)
- **Reactivation emails** moved from Sprint 3 to Sprint 1 (S1-13) because of the Dec 12 send date.
- **/winter-eoc-reset** fast-tracked into Sprint 1 (owner decision A3); Sprint 2 only moves it onto the shared template.
- **"Un-gate How It Works"** re-scoped to a redirect: there's no /how-it-works page, and the home page section already exists.
- **"8 sends"** = the 8 future rows of Calendar Part 5. The Dec 1 row is the reactivation send (S1-13).
- **Analytics** = lead-level attribution through existing `leads` fields plus UTM capture. No new vendor. If the owner later wants Vercel Analytics or GA4, that's a new ticket.

## Owner-only tasks (not code)
- Paste the Directive amendments (DP-5).
- Create a Stripe payment link or price for the $349 Winter clinic in the Stripe dashboard (payment code is do-not-touch).
- Send the emails. Claude Code never sends mail to customers.
- Run the Dec 19 gate.
- Verify competitor prices for /compare.
- Answer DP-1, DP-2 and DP-4 by the dates above.
