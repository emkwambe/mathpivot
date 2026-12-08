# MathPivot — Repo & Production Reference

**Permanent reference.** Maintained in parallel with sprint docs. Any PM or coding agent must read this before planning a deploy.

**Last updated:** 2026-12-08.
**Change log at bottom.**

---

## 1. Repository

| Field | Value |
|---|---|
| GitHub owner/repo | `emkwambe/mathpivot` |
| Visibility | **Public** — nothing confidential (API keys, business-model terms) in commit history |
| Local path on operator machine | `C:\Users\HP\Documents\mathpivot` |
| Primary stack | Next.js 16.1.1 (App Router, Turbopack) · React · TypeScript · Supabase · Stripe · Resend · Sentry · Jest · Playwright |

## 2. Branches

| Branch | Role | Who deploys from it |
|---|---|---|
| **`claude/stabilize-mathtutoros-ZLnOZ`** | **PRODUCTION.** The live `https://www.mathpivot.com` is served from this branch. `vercel --prod` from this branch alias-switches `www.mathpivot.com` to its latest build. | Owner, manually |
| `claude/mathpivot-tutoros-setup-mLn92` | Legacy setup branch. 145 commits behind. Do not merge into or deploy from. | Nobody |
| `review/mp-m1-s1-base` | Temporary review-only base used for PR #2 (S1 diff). Delete after PR close. | Nobody |
| `main` | **Not used.** Do NOT push here. | Nobody |

### Why production runs from a `claude/...` branch

The branch was created by a Claude Code session months ago and became the de facto trunk before `main` could be renamed. The "stabilize" prefix is historical — it is now mainline. **Never rename it; Vercel's Production branch setting points at this exact string.**

### Sprint branches (temporary)

Per the Dec 8 Sprint 1 implementation prompt, each sprint creates its own branch (`sprint-1`, `sprint-2`, `sprint-3`) from the production branch, opens a PR into the production branch, and merges after review. The production branch is the **base** for every sprint.

## 3. Deploy mechanics

```powershell
# From operator machine, in C:\Users\HP\Documents\mathpivot
# with production branch checked out:
vercel --prod
```

- Takes 2–3 minutes typical.
- Aliases `www.mathpivot.com` to the fresh build when build exits 0.
- Vercel preview builds fire automatically on PRs; failed preview build does NOT block manual `vercel --prod` from desktop.
- No GitHub Actions or CI/CD pipeline configured. Deploys are explicit operator actions.

## 4. Vercel configuration

| Setting | Value |
|---|---|
| Vercel project | `mathpivot` (team: eddy-mkwambes-projects) |
| Production branch | `claude/stabilize-mathtutoros-ZLnOZ` |
| Framework preset | Next.js |
| Build command | `npm run build` |
| Install command | `npm install` |
| Node version | Default (currently Node 22) |

### Env vars in Vercel (names only; values managed in Vercel Dashboard)

Production scope only:

- `STRIPE_SECRET_KEY` — live key. Last rotated **2026-11-24** to `sk_live_...` with "Full access except sensitive operations" permissions (new unified-key model). Previous `sk_live_...hr2c` rotated with immediate expiry.
- `STRIPE_WEBHOOK_SECRET` — webhook endpoint for `/api/stripe/webhook`.
- `STRIPE_SUBSCRIPTION_WEBHOOK_SECRET` — webhook endpoint for `/api/stripe/subscription-webhook`.
- `STRIPE_PRICE_ID_FOUNDATION` — must charge $379/month. Verify in Stripe Dashboard → Products before every deploy that changes pricing display.
- `STRIPE_PRICE_ID_ACCELERATION` — $549/month.
- `STRIPE_PRICE_ID_ADVANCED` — $649/month.
- `STRIPE_PORTAL_CONFIGURATION_ID` — billing-portal configuration (if set).
- `SUPABASE_SERVICE_ROLE_KEY` — rotated **2026-11-24** to new `sb_secret_...` unified format. Variable name intentionally kept as `SUPABASE_SERVICE_ROLE_KEY` even though the value is now `sb_secret_...` — code reads this exact name.
- `RESEND_API_KEY` — email sends.
- `EMAIL_FROM` — "MathPivot <noreply@mathpivot.com>" or similar.
- `NEXT_PUBLIC_APP_URL` — `https://www.mathpivot.com`.
- `SENTRY_DSN`, `SENTRY_AUTH_TOKEN` — Sentry wiring.

All environments scope:

- `NEXT_PUBLIC_SUPABASE_URL` — `https://qpoiufyjancwijjkiaui.supabase.co`.
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` — still the legacy JWT (`eyJ...`). Supabase retires legacy keys early 2027; swap to `sb_publishable_...` before then.

### Local dev (`.env.local`)

Operator keeps `.env.local` with the SAME Stripe + Supabase values as Vercel Production (live keys). `.env.local` is gitignored. Alternative test-mode `.env.local` is kept as `.env.local.live.bak` when swapping for test-mode dev.

**Current risk:** `npm run dev` from operator machine hits real Stripe and real Supabase. Mistyped action = real money / real data. S2 pre-work should document a test-mode `.env.local` pattern.

## 5. External services

| Service | Account | Rotation date | Notes |
|---|---|---|---|
| Stripe | Mpingo Systems | 2026-11-24 (sk_live_) | Live mode. Statement descriptor: `MPINGO*MATHPIVOT`. |
| Supabase | project ref `qpoiufyjancwijjkiaui` | 2026-11-24 (service role → sb_secret) | Database + Auth. Service role key scoped Production only in Vercel. |
| Resend | — | — | Sender: `noreply@mathpivot.com`. BCC on all transactional: `mathpivot@mpingo.ai`. |
| Sentry | — | — | Project wired via `@sentry/nextjs`. Known deprecation warnings (framework hygiene) — see sprint docs. |
| Vercel | eddy-mkwambes-projects | — | Deploys from production branch. Preview deploys from every PR. |

## 6. Business state (as of 2026-12-08)

- **Zero paying customers.**
- **Zero activated coaches.** One applicant (Nigussie Guluma, `nigussiegul1660@gmail.com`) partially through onboarding.
- Means: pricing changes, Stripe Product/Price swaps, and schema migrations can be run without grandfathering logic. This window closes the moment the first Winter clinic family pays (planned Dec 28).

## 7. Known do-not-touch list (regression-watch)

1. Payment flows: Stripe checkout, subscription webhook, `scripts/stripe-reconcile.ts`, quarterly prices, statement descriptor `MPINGO*MATHPIVOT`.
2. Privacy / Terms pages. COPPA / FERPA copy anywhere.
3. Free diagnostic flow + grade-picker URLs.
4. `/summer` URL + its waitlist form + `summer_clinic_waitlist` lead source + admin summer-waitlist page.
5. Existing public URLs (no renames without 301 redirects).
6. Four source docs in `strategypivot Dec_2026/` (read-only reference).

## 8. Known live bugs blocking value capture

| Bug | Impact | Fix tracked in |
|---|---|---|
| Webhook never provisions `student_user_id` on `program_subscriptions` | Every paid family un-placeable; blocks clinic→year-round conversion | MP-M1 S2 Tasks 1–3 |
| Public signup allows anyone to pick "Coach" role | Security defect; bypasses coach application pipeline | MP-M1 S2 Task 5 |
| `cohort_read` / `diagnostic_read` RLS policies use `USING (true)` | Latent leak; currently blocked by anon SELECT grant revocation, not by policy | MP-M1 S3 Track A |
| Three build warnings: Sentry hook, `middleware`→`proxy`, `metadataBase` | Noise in every build log; will error in future Next upgrade | MP-M1 S1.5 (orphaned; fold into a Sprint 1 Batch-C pass) |

## 9. Change log

- **2026-12-08** — initial doc. Codifies the Nov 24 Stripe + Supabase rotations and the Dec 8 strategy-pivot context. Written in response to PM blocker request.

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01Qjoh5TNLXgQyXHU7KQUouF
