# Directive amendments — owner decisions of 2026-12-08 (batch B)

**Status:** Owner-approved on 2026-12-08, same session as batch A. Same binding weight as the Implementation Directive until the Directive file is updated. Supersedes batch A and the Directive wherever they disagree.

**Precedence (updated):** Directive > amendments batch B (this file) > amendments batch A (`directive-amendments-2026-12-08.md`) > Fixes / Kit / Calendar docs > Dossier.

---

## B1 — Postal address for email compliance

For CAN-SPAM compliance, every outgoing marketing/transactional email footer carries:

> Mpingo Systems LLC · 3120 Rumble St, Charlotte, NC 28269

Applies to reactivation emails 2A/2B (Sprint 1 S1-13) and all Sprint 3 chaining-calendar sends. A commercial mail-receiving service may replace this address later; until then, the Charlotte address ships.

## B2 — DP-6 ruling

The clause "roughly half the cost of daily one-on-one tutoring programs" is **replaced** with:

> at a fraction of the cost of daily 1:1 tutoring

Applies to:
- Directive §2 /for/schools summary line.
- Execution Kit Part B reference sentence.
- Sprint 1 tickets S1-06 and S1-07 ship with the new wording.

The `BENCH` line (San Diego COE $2,500–$4,000 per student per year) continues to ship alongside it.

## B3 — Coach-earnings language reconciled (supersedes MP-M1 D3)

The per-session compensation model (not revenue share) is codified. Full-portfolio size is 12–15 students. Career-lifecycle portfolio range is 3–15 students from first assignment through full capacity.

### Approved strings (replaces s1-tickets table entries)

| Key | String (verbatim) |
|---|---|
| `COACH_HOME` | Earn $2,000–$5,000/month with a full portfolio of 12–15 students. |
| `COACH_CAREERS` | Up to ~$5,000/month at full capacity — a portfolio of 12–15 students across our three programs. Per-session compensation details are shared during the application process. |
| `PORTFOLIO` | 3–15 students — from first assignment through full capacity. |

### Forbidden (anywhere in `src/` public pages after Sprint 1)

Adds to the existing forbidden list in s1-tickets:

- `7,000` (coach-earnings figure from MP-M1 S1 — must come off `/careers` and `/share`)
- `3-8 students`, `3–8 students`, `3-12`, `3–12` (prior portfolio ranges)
- `60%` as a published coach-revenue-share figure anywhere on a public page

### Sprint 1 ticket impact

- **S1-05** ships with the revised `COACH_HOME` on homepage and `/share`, `COACH_CAREERS` on `/careers`, and `PORTFOLIO` wherever a portfolio range appears.
- MP-M1 S1 Task 4 shipped `"Up to ~$7,000/month at full capacity"` on live production `/careers` on 2026-11-24. **That string is wrong per this amendment and must be replaced in the first Sprint 1 Batch A deploy on Dec 10.**

### Internal math verification (not public)

| Scenario | Per student / month | 12 students | 15 students |
|---|---|---|---|
| Foundation (2/wk · $26–$30 per session) | $225–$260 | $2,700–$3,120 | $3,375–$3,900 |
| Acceleration (3/wk) | $337–$390 | $4,044–$4,680 | $5,055–$5,850 |
| Advanced (3/wk + monthly 1:1) | $360–$420 | $4,320–$5,040 | $5,400–$6,300 |

$2,000 floor anchors to a 12-student Foundation portfolio. $5,000 ceiling anchors to a 15-student portfolio weighted toward Acceleration/Advanced. Rate card: coach $26–$30 per session; 4.33 weeks per month.

Numbers above are for coach-recruitment and institutional-reverse-engineering reference. They do not ship on public pages.

## B4 — Stripe Winter Clinic Payment Link

Owner creates in Stripe Dashboard (live mode):

- **Product:** `MathPivot Winter EOC Reset Clinic` · one-off · $349.00 USD · description: "6 days of focused, diagnostic-driven coaching. $150 credited toward year-round coaching when you enroll within 60 days."
- **Payment Link:** custom fields = parent name (required text), student name (required text), student grade (required dropdown: 6–12), preferred wave (required dropdown: Wave 1 Dec 28 – Jan 2 / Wave 2 Jan 3 – 8 / Either).
- **Success URL:** `https://www.mathpivot.com/winter-eoc-reset/success` (Sprint 1 S1-12 creates the route).
- **Payment link URL:** owner records it here after creation and hands to Sprint 1 S1-12 for embed.

Record:

```
WINTER_CLINIC_PAYMENT_LINK = https://buy.stripe.com/...  (TODO owner)
```

## B5 — Repo and production branch reference

Permanent reference now lives at `docs/REPO-AND-PRODUCTION-REFERENCE.md` (added 2026-12-08). PM and any coding agent must read it before planning a deploy. Key facts it codifies:

- Production branch is `claude/stabilize-mathtutoros-ZLnOZ` (unusual name, de facto trunk).
- Vercel deploys from that branch on `vercel --prod`.
- Nov 24 Stripe sk_live_ rotation and Supabase sb_secret_ swap are recorded.
- Business state: zero paying customers, zero activated coaches.

## Open — handled outside this file

- **DP-1 Co-op pricing %** (blocks S3-08). Owner-decision pending.
- **DP-2 Competition Intensives AMC timing** (blocks S2-06). Owner-decision pending.
- **DP-3 `/about` "2–3x/week" and "state compliance" overclaim** (flag only; no ticket).
- **DP-4 Email copy for 8 chaining sends** (blocks S3-01 copy). Owner approves each DRAFT template before send.

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01Qjoh5TNLXgQyXHU7KQUouF
