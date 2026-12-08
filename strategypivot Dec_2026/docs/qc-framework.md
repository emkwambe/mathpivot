# QC framework — applies to every ticket in every sprint

## 1. Definition of Done (every ticket)
A ticket is done only when **all** of these are true:
1. Every acceptance criterion in the ticket is checked, with evidence in the PR description (command output, screenshot, or URL).
2. Only the files listed in the ticket changed (`git diff --stat` attached). Any extra file is justified in the PR or reverted.
3. `npm run lint`, `npm run build`, `npm run test:unit` pass. `npm run test:e2e` passes for any ticket that touches a public page or form.
4. The content, consistency and technical gates below pass for every page the ticket touches.
5. Nothing on the regression watch-list changed (section 6).
6. Reviewed on staging (Vercel preview) by the owner, logged out, on desktop and on a phone.
7. One commit per ticket, message `S<sprint>-<nn>: <title>`.

## 2. Content QC gate (statistics)
**Rule:** every outcome, funding or market-size statistic on the public site must be, word for word, one of the approved strings: Directive §1 plus Amendment A1 (`BENCH`). No other statistics, ever. If a needed string isn't approved, **stop and ask the owner**.
**Scope (Amendment A2):** pricing-comparison claims (competitor prices on /compare) get the lighter pass in S1-08 instead: source-verified, framing line, "last verified" date.

**Automated check (PowerShell, run from the repo root before every deploy):**
```powershell
# 1) Forbidden strings in source: must print nothing
$forbidden = '73%','49%','6.8 billion','esearch-optimal','ESSER','<2%','ess than 2%','lowest share','7,000','#1 outsourced','$200–$800'
$files = Get-ChildItem src\app, src\lib, src\components -Recurse -Include *.ts, *.tsx
$files | Select-String -SimpleMatch -Pattern $forbidden

# 2) Approved strings present
$required = 'the highest share ever recorded', 'NCES School Pulse Panel', 'Fewer than 1 in 10',
            'Johns Hopkins Homeschool Research Lab', 'Families spend billions on tutoring every year'
foreach ($s in $required) {
  if ($files | Select-String -SimpleMatch -Pattern $s | Select-Object -First 1) { "OK       $s" } else { "MISSING  $s" }
}

# 3) Same forbidden check against the LIVE site after deploy
$pages = '/', '/partnerships', '/for/schools', '/for/homeschool', '/about', '/careers', '/share', '/compare', '/coaches'
foreach ($p in $pages) {
  $html = (Invoke-WebRequest "https://www.mathpivot.com$p" -UseBasicParsing).Content
  foreach ($f in $forbidden) { if ($html.Contains($f)) { "FAIL $p contains '$f'" } }
}
```
Claude Code may run the same checks with `rg` or `grep`. What matters is the result: no forbidden hits, and no required string missing.
**Manual check:** read every rendered page the ticket touches. Any percentage, dollar market size or research claim must match an approved string exactly.

## 3. Consistency QC gate
| Item | Rule | Check |
|---|---|---|
| Consumer prices | $379 / $549 / $649; quarterly $1,023.30 / $1,482.30 / $1,752.30; range "$379–$649" | `grep -rnoE '\$[0-9][0-9,.]*' "src/app/(public)" src/app/landing-page-client.tsx src/lib/persona-landing-content.ts \| sort \| uniq -c` and review every figure |
| Cohort size | "typically 5 students, never more than 6" / "5–6" | `grep -rni cohort src/app src/lib` |
| Coach earnings | only "~$5,000"; portfolio "3–15"; full capacity "12–15" | `grep -rniE 'month\|portfolio' "src/app/(public)" src/app/landing-page-client.tsx` |
| Institutional | only the Directive §2 bands; no discount or floor text | review /partnerships, /for/schools |
| Clinic dates | every date comes from `src/lib/clinic-calendar.ts` | `grep -rnE '20(26\|27)-[0-9]{2}-[0-9]{2}\|(December\|January) [0-9]' src` → only config and tests |
| Clinic credits | Winter $150; Spring $100; Summer $75–150 per clinic; Intensives none; expiry 60 days | review window pages + FAQ |

## 4. Technical QC gate
- **Routes:** every new public route is in `PUBLIC_ROUTES` and returns 200 logged out (PowerShell 7+: `(Invoke-WebRequest <url> -MaximumRedirection 0 -UseBasicParsing -SkipHttpErrorCheck).StatusCode`). Dashboard routes still redirect to /login logged out.
- **Links:** zero broken internal links on touched pages (crawl the staging preview, e.g., `npx linkinator <preview-url> --recurse --skip "^(?!<preview-url>)"`).
- **Forms:** each form touched submits on staging, creates the expected `leads` row (source + source_detail), shows a success state, and validates required fields.
- **Mobile:** 375 px and 768 px: no horizontal scroll, tap targets ≥ 44 px, tables scroll or stack.
- **Accessibility:** one H1 per page, logical heading order, labeled inputs, visible focus, color contrast AA; Lighthouse Accessibility ≥ 90.
- **Performance:** Lighthouse mobile Performance ≥ 80 on new pages; no new third-party scripts.
- **Metadata:** every new page has a unique title, a description and a canonical URL (full SEO in S3-04).
- **Email:** test send renders in Gmail desktop and mobile; footer has the unsubscribe line and postal address; dry run is the default.

## 5. Launch checklist (per sprint)
1. **Staging review:** Vercel preview from the sprint branch; owner walks every touched page logged out (desktop + phone); all three gates pass; evidence in PRs.
2. **Owner approval:** explicit "approved for production" from the owner on the sprint PR or batch. Separate approval for any email send.
3. **Pre-deploy:** apply any Supabase migration to production **first** (S2-07); tag the last good production commit `pre-s<N>-<batch>`.
4. **Deploy:** merge to the production branch; Vercel deploy.
5. **Verify live (within 30 min):** re-run the content grep against the live HTML (`curl -s https://www.mathpivot.com/<page> | grep …`); spot-check each touched page; submit one real waitlist test lead (then mark it test in admin); check Sentry for new errors.
6. **Rollback plan:** Vercel "Promote to production" on the previous deployment (instant). Code: `git revert` the batch merge. Config-only incidents (wrong dates): edit `clinic-calendar.ts` and redeploy. Migrations are additive only, so no DB rollback is needed. Emails can't be recalled, so they're gated by dry run + owner approval.

| Sprint | Batches |
|---|---|
| 1 | Batch A (S1-01…S1-12) **Dec 10** · Email send (S1-13) **Dec 12** · Batch B (S1-08, S1-14, S1-15) by Dec 21 |
| 2 | Batch A (S2-01, S2-02, S2-08, S2-04) · Batch B (S2-07 migration → S2-03) · Stretch (S2-05, S2-06) |
| 3 | Batch A (S3-04…S3-07) · Batch B (S3-01…S3-03, S3-08, S3-09) before the **Jan 20** send |

## 6. Regression watch-list (must NOT change)
- **URLs:** /summer, /pricing, /compare, /partnerships, /for/[persona], /diagnostic and all grade-picker URLs, /careers, /coach-apply, /coaches, /about, /enroll, /get-started, /flyer/*, /share. No renames without 301s.
- **Payments:** Stripe checkout, subscriptions, webhooks, `scripts/stripe-reconcile.ts`, statement descriptor **MPINGO*MATHPIVOT**, the quarterly prices.
- **Legal:** Privacy and Terms pages; COPPA / FERPA language (diagnostic and anywhere else). `grep -rn "COPPA\|FERPA" src` output must be identical before and after each sprint.
- **Diagnostic:** the free diagnostic flow, grade picker, and results email.
- **Summer waitlist:** form fields, grade options 5–11, `summer_clinic_waitlist` lead source, admin summer-waitlist page.
- **Auth:** middleware role routing; only additions to `PUBLIC_ROUTES`.
- **Source documents:** the five files in `strategypivot Dec_2026/` are read-only.
