# Sprint 3 tickets — Funnel and measurement
**Dates:** Tue Jan 5 – Mon Jan 18, 2027 · **Date-driven:** Jan 20 Spring Sprint announcement send (needs S2-05, S3-01–S3-03).
**Binding sources:** Calendar Part 5 · Directive §1/§3/§5 · Kit Part C (co-op, pending DP-1)

### S3-01 · Chaining email templates (8 sends)
- **Source:** Calendar Part 5
- **Files:** `src/lib/email/` templates: `amc1012-enrollment` (Nov 1), `amc8-intensive` (Jan 5), `spring-announce` (Jan 20), `spring-last-seats` (Mar 1), `summer-early-access` (Apr 1), `summer-public` (May 15), `summer-followup-fall-diagnostic` (Jul 15), `fall-diagnostic-campaign` (Sep 1)
- **Copy rule (DP-4):** no source copy exists. Claude Code drafts **only** from approved page copy (window pages, hub, Directive §1/§2 strings) and marks each template `status: "DRAFT — owner approval required"`. No new statistics, prices, dates or claims. Dates come from `clinic-calendar.ts`. Every template has the compliance footer from S1-13 and UTM links `utm_source=email&utm_campaign=<template-id>`.
- **Acceptance:** [ ] 8 templates render with test data · [ ] Every number in every template appears in `clinic-calendar.ts` or the approved-strings list · [ ] Every template has the footer + UTM · [ ] All flagged DRAFT.
- **Depends on:** S2-01, DP-4 · **Effort:** M

### S3-02 · Audience segments per send
- **Source:** Calendar Part 5 "Audience" column
- **Files:** `scripts/segments.ts` (read-only queries)
- **Change:** one named segment per row: Advanced-tier + competition families; competition families + Winter Reset graduates; Winter Reset graduates first, then all; waitlist (spring); Spring Sprint graduates (48h priority), then all; all + homeschool lists; clinic families; all lists. Where the data to define a segment doesn't exist (e.g., "homeschool lists", "graduates" if clinic attendance isn't recorded), output **a decision point** in the PR, don't approximate.
- **Acceptance:** [ ] Each segment returns a count on staging or is listed as a decision point · [ ] Dedupe + suppression applied · [ ] Read-only.
- **Depends on:** S2-07 · **Effort:** M

### S3-03 · Send runbook + generalized send script
- **Files:** generalize `scripts/send-reactivation.ts` → `scripts/send-campaign.ts --template --segment [--dry-run default]`; `docs/runbooks/email-calendar.md` (send dates, template, segment, owner checklist)
- **Acceptance:** [ ] Dry run is the default · [ ] Idempotent per (template, email) · [ ] Runbook lists all 8 sends with dates and the 48-hour early-access ordering (priority segment first, public 48 h later).
- **Depends on:** S3-01, S3-02 · **Effort:** S

### S3-04 · SEO metadata for clinic pages
- **Files:** `/clinics`, `/winter-eoc-reset`, `/spring-test-sprint`, `/competition-intensives`, `/summer` page metadata
- **Change:** unique `title` (≤60 chars), `description` (≤155 chars, from page copy), `alternates.canonical` (absolute https://www.mathpivot.com URL), Open Graph title/description/url/image (existing OG image if present).
- **Acceptance:** [ ] View-source on each page shows `<title>`, `meta name="description"`, `link rel="canonical"`, `og:title`, `og:description`, `og:url` · [ ] Titles unique across the site.
- **Depends on:** S2-03…S2-06 · **Effort:** S

### S3-05 · Structured data (JSON-LD) for clinics
- **Change:** each window page outputs `Course` JSON-LD with `hasCourseInstance` items built from `clinic-calendar.ts` upcoming sessions (startDate, endDate, courseMode "online", offers price USD). No instance is emitted when no dates are set. The hub outputs `ItemList` of the four pages.
- **Acceptance:** [ ] View-source shows `<script type="application/ld+json">` on each page · [ ] Google Rich Results Test / schema.org validator passes with no errors on staging HTML · [ ] Dates and prices match the config.
- **Depends on:** S2-01 · **Effort:** M · **Cut-line:** second to drop.

### S3-06 · Sitemap + robots
- **Change:** inspect for an existing `app/sitemap.ts` / `robots.ts`; add the five clinic URLs (create minimal files only if none exist; never block existing routes).
- **Acceptance:** [ ] `/sitemap.xml` lists /clinics, /summer, /winter-eoc-reset, /spring-test-sprint (if shipped), /competition-intensives (if shipped) · [ ] `robots.txt` doesn't disallow them.
- **Depends on:** S2 pages · **Effort:** S

### S3-07 · Attribution events (no new vendor)
- **Source:** PM decision (audit F5)
- **Change:** all clinic waitlist forms, the diagnostic start from clinic pages, and the partnership form persist `utm_source`, `utm_campaign` and the referring clinic page into `source_detail` (append `;utm_source:…;page:…`). Clinic CTAs to the diagnostic add `?from=<slug>`, and the diagnostic lead records it.
- **Acceptance:** [ ] A staging submission with UTMs stores them · [ ] The diagnostic flow and grade-picker URLs are otherwise unchanged (regression list) · [ ] No third-party script added.
- **Depends on:** S2-07 · **Effort:** M

### S3-08 · Co-op pricing block on /for/homeschool — BLOCKED on DP-1
- **Source:** Kit Part C (co-op line only; the Kit's $429/$349 homeschool prices are **not** used — Directive §2 tiers)
- **Change:** after the recommended-program block: "Co-op pricing available: 4+ families enroll together and each saves {DP-1 %} — ask about setting up a co-op cohort." CTA → /partnerships (organization type "Homeschool co-op").
- **Acceptance:** [ ] Percentage matches the DP-1 ruling exactly · [ ] No other price added to the page · [ ] Link pre-selects or names the homeschool co-op type.
- **Depends on:** DP-1 · **Effort:** S · **Cut-line:** first to drop if DP-1 isn't ruled by Jan 12.

### S3-09 · Conversion report: all windows
- **Change:** extend `scripts/clinic-conversion-report.ts` to every window and source variant (`clinic_waitlist` + Sprint 1 `website` rows + `summer_clinic_waitlist`).
- **Acceptance:** [ ] One row per window × credit amount · [ ] Read-only.
- **Depends on:** S1-14, S2-07 · **Effort:** S

## Sprint 3 totals
9 tickets · S: 5 · M: 4 · ≈ 13 h
