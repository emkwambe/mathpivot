# Directive amendments — owner decisions of 2026-12-09 (batch C)

**Status:** Owner-approved 2026-12-09. Same binding weight as the Implementation Directive. Supersedes batches A and B and the Directive wherever they disagree.

**Precedence:** Directive > batch C (this file) > batch B > batch A > Fixes / Kit / Calendar docs > Dossier.

---

## C1 — Winter EOC Reset schedule

Coaching meetings run **Monday through Saturday**, three cohorts a day, Eastern time:

| Cohort | Time (ET) |
|---|---|
| Morning 1 | 10:00–11:00 AM |
| Morning 2 | 11:00 AM–12:00 PM |
| Midday | 12:00–1:00 PM |

| Wave | Dates | Change |
|---|---|---|
| Wave 1 | Mon Dec 28 – Sat Jan 2 (includes Fri Jan 1) | unchanged |
| Wave 2 | **Mon Jan 4 – Sat Jan 9** | **was Sun Jan 3 – Fri Jan 8** |

- Directive §3 window text changes from "Dec 28–Jan 8" to **"Dec 28–Jan 9"**.
- Amendment A3 config values change: wave-2 `start: "2027-01-04"`, `end: "2027-01-09"`. Sprint 1 ticket S1-11 ships these values in `src/lib/clinic-calendar.ts`.
- Each wave has its own cohorts: one Zoom recurring meeting per cohort per wave (6 links).
- Capacity: 6 seats per cohort, 18 per wave, 36 total.

## C2 — Dec 19 gate, per cohort

The A3 gate (Wave 1 needs at least 10 confirmed seats) still applies to the wave as a whole. In addition, a cohort with fewer than **3** confirmed students on Dec 19 is merged into a neighbouring time; the families get a personal note offering the new time or Wave 2.

## C3 — Stripe Payment Link fields (corrects batch B, B4)

Stripe Checkout allows at most **3 custom fields**. B4 specified four. Replace them with:

1. **Student's full name** — text, required
2. **Student's grade** — dropdown 6–12, required
3. **Wave and time** — dropdown, required:
   - Wave 1 (Dec 28 – Jan 2) · 10–11 AM ET
   - Wave 1 (Dec 28 – Jan 2) · 11 AM–12 PM ET
   - Wave 1 (Dec 28 – Jan 2) · 12–1 PM ET
   - Wave 2 (Jan 4 – 9) · 10–11 AM ET
   - Wave 2 (Jan 4 – 9) · 11 AM–12 PM ET
   - Wave 2 (Jan 4 – 9) · 12–1 PM ET
   - Any wave or time

The parent's name comes from the billing name Stripe already collects.

## C4 — Contact address

Reply-to and contact address for clinic emails: **mathpivot@mpingo.ai**.

## Open — flagged, not decided

- **No break between cohorts.** The three meetings run back to back, so the CLAUDE.md 10-minute grace period can't be used and the coach has no gap between groups. Consider 10:00, 11:15 and 12:30 starts, or ending each meeting at :50.
- **New Year's Day.** Wave 1 meets on Friday, January 1. The confirmation email says so; expect some absences.

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01Qjoh5TNLXgQyXHU7KQUouF
