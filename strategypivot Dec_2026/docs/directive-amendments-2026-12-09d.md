# Directive amendments — owner rulings of 2026-12-09 (batch D)

**Status:** Owner rulings on the Phase A discovery report (2026-12-09). Binding once committed. Supersedes batches A–C and the Directive where they disagree.
**Precedence:** Directive > D (this file) > C > B > A > source docs.

---

## D1 — Unapproved statistics in `src/lib/persona-landing-content.ts`

Directive §1 permits only the approved statistic strings anywhere on the site.

| Line | Current | Ruling |
|---|---|---|
| ~351 (falling-behind persona) | "24% of US families used tutoring in 2025. But less than 2% receive high-quality, structured coaching…" | Replace the whole statistic with the approved `FEW` string: "Fewer than 1 in 10 students receives the kind of tutoring research supports." |
| ~156 | "300,000+ students register for AMC each year" | Remove the figure. Keep the surrounding sentence only if it still reads correctly without it; otherwise remove the sentence. |
| ~176 | "$10,000–$20,000/year" | Remove the figure, same rule. |
| ~416 | "$1,300–$3,000/year" | Remove the figure, same rule. |

Where removing a figure leaves a sentence that needs rewording, the implementer proposes the wording, using only words already on the page, and shows it to the owner before committing.

## D2 — Coach earnings: corrections to batch B (B3)

The batch B floor was wrong: its own internal table puts a 12-student Foundation portfolio at $2,700–$3,120 a month, above $2,000.

| Key | Ruling (verbatim) |
|---|---|
| `COACH_HOME` | Earn $2,500–$5,000/month with a full portfolio of 12–15 students. |
| `COACH_CAREERS` | unchanged from batch B |
| `PORTFOLIO` | The required element is the range **"3–15 students"**. The phrase "from first assignment through full capacity" is used where it reads naturally and may be dropped elsewhere. |

Both ends of the range sit at or below what the rate card produces for a full portfolio ($2,701 minimum, 12 Foundation students at $26; above $5,000 for 15 students on the 3-session tiers), so the claim holds as a floor and a typical ceiling.

**Placements:**
- `careers/page.tsx` ~113: "3–15 students across Foundation, Acceleration, and Advanced programs — from first assignment through full capacity. You know…" (rest unchanged)
- `landing-page-client.tsx` ~1016: "3–15 students who stay with you long-term…" (en dash; rest unchanged)
- `share/page.tsx` ~64: "Named student portfolio (5–6 students)" is the cohort size, mislabeled. Change to "Named cohort (5–6 students)".

## D3 — Winter clinic enrollment page and success page

- `/winter-eoc-reset` primary CTA: **"Enroll — $349"**, opening the Stripe payment link (`TODO(owner)` placeholder until the URL is supplied). The waitlist form stays below it for families whose dates don't fit, labelled "Dates don't work? Join the waitlist →".
- The page shows the cohort times from config: Monday–Saturday, 10–11 AM, 11 AM–12 PM, 12–1 PM ET (batch C).
- **Success page `/winter-eoc-reset/success`** (must load logged out; covered by the `/winter-eoc-reset` entry if `PUBLIC_ROUTES` matches by prefix, otherwise add it), approved copy:

> # You're enrolled.
> Your student's seat in the Winter EOC Reset Clinic is confirmed. Your payment receipt from Stripe is on its way.
>
> **What happens next**
> We'll email your cohort time and Zoom link from mathpivot@mpingo.ai before your wave starts.
> Between sessions? Take the free diagnostic now and your results carry over. **[Take the free diagnostic →]**
>
> $150 credited toward year-round coaching when you enroll within 60 days.
>
> Questions? Write to mathpivot@mpingo.ai.

- **No payment-code change in Phase A.** Payment-link purchases are not written to the database; the Dec 19 gate counts confirmed seats in the Stripe Dashboard (filter by the Winter clinic product). Recording clinic purchases in the database is a Phase B ticket.

## D4 — R-01 payment-flow exception and design

- **Owner approves** R-01 editing `src/app/api/stripe/subscription-webhook/route.ts`, limited to `handleSubscriptionCheckoutCompleted`. No other payment code changes. This is the only exception to the do-not-touch list in Phase A.
- **Student account email:** checkout collects no student email, and Supabase requires one. Use a non-deliverable placeholder on a subdomain MathPivot controls with no mail service: `s-<first 8 chars of the subscription id>@students.mathpivot.com`. Nothing is ever sent to it; the owner confirms `students.mathpivot.com` has no MX record or catch-all mailbox. Do not reuse the `Welcome123!` password pattern; create the user without a password.
- **Role:** pass `role: "student"` in user metadata so `handle_new_user` does not create a second family.
- **No student login email in Phase A.** R-01's job is a placeable `student_user_id`. The parent welcome email is unchanged. Giving the student their own login (parent sets a real email from the dashboard) is a Phase B ticket.
- Both migrations (`link_student_to_family`, `handle_new_user` ignoring `role=tutor`) are applied to production by the owner **before** the deploy that uses them.

## D5 — Partnerships pricing heading (S1-07)

Keep **"Partnership Pricing — Effective 2027–28 School Year"** as written. Districts set next year's budgets in spring 2027; current-year pilots are quoted individually.

## D6 — Records

- The clinic confirmation email template is committed at `docs/templates/winter-clinic-confirmation-email.md`. It is sent by the owner, not by code.

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01Qjoh5TNLXgQyXHU7KQUouF
