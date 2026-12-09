# Sprint 2 tickets — Evergreen clinic calendar
**Dates:** Tue Dec 22, 2026 – Mon Jan 4, 2027 · **Capacity:** ~10 h (holidays + Winter clinic delivery)
**Binding sources:** Directive §3, §4 · Calendar doc Parts 1–4 · Amendment A5 (credit wording)
**Order:** S2-01 → S2-02 → S2-08 → S2-04 → S2-03 → S2-07 → (stretch) S2-05 → S2-06

## Window data (all from Calendar doc + Directive §3; goes into `clinic-calendar.ts` only)
| Slug | Name | Price | Credit | Notes |
|---|---|---|---|---|
| `summer` | Summer Readiness | $249–549 (4 clinics, per `summer-season.ts`) | $75 / $100 / $100 / $150 per clinic (existing) | URL /summer preserved |
| `winter-eoc-reset` | Winter EOC Reset | $349 | $150 | from Sprint 1 |
| `spring-test-sprint` | Spring Test Sprint | EOG Sprint $349 · Algebra 1 EOC Sprint $449 | $100 each | dates: owner fills (spring break) |
| `competition-intensives` | Competition Intensives | AMC 8 $549 · AMC 10/12 $699 | **none** | DP-2 open |

---

### S2-01 · Generalize `clinic-calendar.ts` to four windows (summer reads from it)
- **Source:** Directive §3 ("ONE config value")
- **Files:** `src/lib/clinic-calendar.ts`, `src/lib/summer-season.ts`
- **Change:** add `summer`, `spring-test-sprint` and `competition-intensives` entries (tracks per window: name, grade label, length, price, credit). Move summer dates into `clinic-calendar.ts`. `summer-season.ts` keeps **all its current exports and signatures** (`SUMMER_CLINICS`, `clinicDateLabel`, `waveStartLabel`, `isUpcoming`) as thin wrappers so existing imports (flyers, admin, persona) don't change. Unknown dates use `nextMonthHint` (e.g., "June 2027") and render "Next session: June 2027. Join the waitlist →".
- **Acceptance:** [ ] `grep -rnE "20(26|27)-[0-9]{2}-[0-9]{2}" src --include=*.ts* ` returns date literals only in `clinic-calendar.ts` (and tests) · [ ] Existing summer unit/e2e tests pass unchanged · [ ] /summer, /flyer/summer and admin summer-waitlist render identically to before (screenshot diff).
- **Depends on:** S1-11 · **Effort:** M

### S2-02 · Shared window-page template components
- **Source:** Calendar Part 3
- **Files:** `src/components/clinics/` — `NextSessionBlock`, `ClinicCrossLinks`, `ClinicFaq`, `CreditLine`, reusing `ClinicWaitlistForm`
- **Change:** `NextSessionBlock` renders Calendar Part 3 §5 text from config. `ClinicCrossLinks` renders "Also in the clinic calendar" (the other three windows + "The full clinic calendar →" /clinics). `ClinicFaq` renders the 4 FAQ items; the credit answer is "$[credit] of your clinic fee is credited to year-round enrollment within 60 days." For competition-intensives the answer is "Competition Intensives don't carry a coaching credit." For summer (several credits): "$75–$150 of your clinic fee, depending on the clinic, is credited to year-round enrollment within 60 days."
- **Acceptance:** [ ] Component tests for each credit variant · [ ] No window copy hardcoded in components (all props/config) · [ ] FAQ uses semantic `<details>` or an accessible accordion (keyboard operable).
- **Depends on:** S2-01 · **Effort:** M

### S2-03 · /clinics hub + main nav + footer links
- **Source:** Calendar Parts 1–2
- **Files:** new `src/app/(public)/clinics/page.tsx`; `src/middleware.ts` (add `/clinics` to `PUBLIC_ROUTES` only); nav and footer components (home `landing-page-client.tsx` nav + shared public footer)
- **Copy:** Calendar Part 2 verbatim (H1, H2, intro, 4-row table, "Every clinic:" line). Table "When" column: the hub keeps the doc's seasonal wording; the "Next session" detail comes from config per row. CTA "Join the clinic waitlist →" → master form with a window selector (S2-07).
- **Acceptance:** [ ] Logged-out 200 · [ ] Table prices match the window data table above exactly · [ ] "Clinics" in the main nav and footer on all public pages · [ ] The existing "Summer" footer link still resolves to /summer.
- **Depends on:** S2-02, S2-07 · **Effort:** M

### S2-04 · /summer: evergreen Next-session block + calendar footer (URL preserved)
- **Source:** Calendar 4C; Directive §3
- **Files:** `src/app/(public)/summer/page.tsx`
- **Change:** replace the "Next season dates to be announced…" notice (and per-clinic `NEXT_SEASON_NOTICE` fallback) with `NextSessionBlock`; add `ClinicCrossLinks`. **Nothing else changes:** clinic cards, prices, credits, waitlist form fields, grade options 5–11, and the form's lead source.
- **Acceptance:** [ ] URL /summer is unchanged, 200 logged out · [ ] No "to be announced" text · [ ] Waitlist submit still creates a `summer_clinic_waitlist` lead (until S2-07 says otherwise) · [ ] Visual diff limited to the date block and footer links.
- **Depends on:** S2-02 · **Effort:** S

### S2-05 · /spring-test-sprint page — STRETCH (must ship by Jan 18)
- **Source:** Calendar 4B + Part 3 template
- **Files:** new `src/app/(public)/spring-test-sprint/page.tsx`; `PUBLIC_ROUTES` add
- **Copy:** Calendar 4B verbatim; tracks and credits from config; Next-session from config (owner supplies spring-break dates; until then `nextMonthHint: "March 2027"` or as the owner says); FAQ + cross-links via components.
- **Acceptance:** [ ] Logged-out 200 · [ ] Contains "$349", "$449", "$100 coaching credit" · [ ] No hardcoded dates · [ ] The waitlist tags window `spring-test-sprint`.
- **Depends on:** S2-02, S2-07 · **Effort:** S

### S2-06 · /competition-intensives page — STRETCH, BLOCKED on DP-2
- **Source:** Calendar 4D + Part 3 template
- **Files:** new `src/app/(public)/competition-intensives/page.tsx`; `PUBLIC_ROUTES` add
- **Copy:** Calendar 4D verbatim **except** the AMC timing parenthetical, which uses the owner's DP-2 ruling. "No coaching credit on intensives — you're buying the result, not a funnel." ships as written.
- **Acceptance:** [ ] Logged-out 200 · [ ] "$549", "$699" present; no credit line other than the no-credit statement · [ ] AMC timing text matches the DP-2 ruling.
- **Depends on:** S2-02, S2-07, **DP-2** · **Effort:** S

### S2-07 · Master clinic waitlist (window tags)
- **Source:** Calendar Part 5 mechanics; Directive §3
- **Files:** new migration `supabase/migrations/00057_clinic_waitlist_source.sql` (`ALTER TYPE lead_source ADD VALUE IF NOT EXISTS 'clinic_waitlist';`); `src/app/actions/leads.ts` (`LEAD_SOURCES`); `ClinicWaitlistForm`; `src/app/(dashboard)/admin/waitlist/page.tsx` (filter by window)
- **Change:** new submissions from clinic pages use `source: "clinic_waitlist"` with `sourceDetail` `window:<slug>;…` (the same structure as Sprint 1). Admin waitlist page gets a window filter that also matches Sprint 1 rows (`source = 'website' AND source_detail LIKE 'clinic_waitlist:%'`). **No backfill/UPDATE of existing rows** (read-time compatibility instead). /summer form: keep `summer_clinic_waitlist` (the admin summer-waitlist page depends on it). The master view includes it as window `summer`.
- **Decision point (stack):** the migration must be applied to production Supabase **before** the deploy that uses it. If the owner's migration process can't guarantee that order, ship the form change in a follow-up deploy. Claude Code stops and reports, doesn't work around.
- **Acceptance:** [ ] Migration is additive only · [ ] Staging submissions from /clinics and /winter-eoc-reset land with the right tags · [ ] The admin filter shows summer, winter (Sprint 1 rows + new) and others · [ ] The admin summer-waitlist page is unchanged.
- **Depends on:** S1-11 · **Effort:** M

### S2-08 · Move /winter-eoc-reset onto the shared template
- **Source:** Calendar Part 3
- **Files:** `src/app/(public)/winter-eoc-reset/page.tsx`
- **Change:** swap inline blocks for `NextSessionBlock`, `ClinicCrossLinks` (now all three other windows + hub), `ClinicFaq`. Visible copy is unchanged apart from the extra cross-links.
- **Acceptance:** [ ] Text diff of the rendered page shows only the cross-link additions · [ ] The Dec 19 gate state (cancelled wave/notice) still renders correctly.
- **Depends on:** S2-02 · **Effort:** S

## Sprint 2 totals
8 tickets (6 committed, 2 stretch) · S: 4 · M: 4 · committed ≈ 10 h
