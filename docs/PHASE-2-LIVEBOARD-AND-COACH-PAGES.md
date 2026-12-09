# Phase 2 Plan — Liveboard + Coach Landing Pages

**Status:** Draft for owner approval · 2026-12-09
**Sequencing:** starts after Dec 8 Sprint 3 closes (Jan 18). Nothing here competes with the Dec 10 / Dec 12 / Dec 19 / Dec 28 dates.
**Inputs:** four research briefs (Liveboard technology, Liveboard teaching workflow, coach-page design, coach-page engineering), run 2026-12-08/09. Vendor sites were blocked from the research session; items marked **(verify)** came from search summaries and must be checked on the live page before committing money.

---

## 0. Owner decisions needed

| ID | Decision | Recommendation |
|---|---|---|
| P2-D1 | What do coaches write on for the Winter clinic (Dec 28 – Jan 8)? | **Interim tool, build Liveboard in January.** See §1. Liveboard v1 is 48–70 h; it cannot be ready by Dec 28 alongside Sprint 1. |
| P2-D2 | Build order: Liveboard or coach pages first? | **Liveboard first.** It improves every meeting for every family. Coach pages have a hard launch gate (§3.5) that no coach meets yet. |
| P2-D3 | Ink engine | **Build our own** (perfect-freehand, MIT) on canvas. Not tldraw (production needs a quote-priced key; editor stops rendering without it). Excalidraw (MIT) is the fallback if coaches need shapes/text boxes quickly. |
| P2-D4 | Realtime | **Supabase Broadcast + Presence** (already in the stack via `src/lib/realtime/notifications.ts`). No new vendor receives student handwriting. |
| P2-D5 | Handwriting-to-LaTeX (Mathpix / MyScript) | **Not in v1 or v2.** Sends minors' handwriting to a third party; needs a data-processing agreement plus separate parental consent under the amended COPPA rule. |
| P2-D6 | Recording meetings | **No.** Snapshots only, with retention named in the parent agreement. |
| P2-D7 | Coach-page bio source | Admin-reviewed `coach_profiles.bio_md` only. Never application essays (hotfix `0036` already removed `why_mathpivot` from the public roster). |

---

## 1. Interim for the Winter clinic (Dec 28 – Jan 8)

Opinion, low-risk option: coach writes on an iPad note app (or Zoom's own whiteboard) **shared over the existing Zoom call**; students watch. Student work comes in via typed answers in Zoom chat or held-up paper on camera. No student data lands in a third-party board.

**Do not use the current in-app board.** `src/components/MathWhiteboard.tsx` and `SessionWhiteboard.tsx` only iframe `https://mathwhiteboard.com` (and desmos.com). Student work entered there sits with a third party we have no agreement with — a COPPA concern for under-13 students (grades 6–7). Hide the "Whiteboards" coach nav entry until Liveboard ships.

Clinic coaches should note what they wished the board did. That list is the best v1 design input we can get.

---

## 2. Track L — Liveboard v1

### 2.1 What v1 is

The shared board a Math Coach teaches on during a live coaching meeting with a cohort of 5–6. Video stays on Zoom. Pattern to copy: Bitpaper-quality ink + Desmos Classroom-style coach control (pacing, pause, snapshots, anonymize).

**Ranked v1 scope**
1. Low-latency coach ink: pen, highlighter, eraser, undo, colours; pressure + palm rejection (`pointerType === "pen"`); iPad and web.
2. Fixed-size pages (not an infinite canvas), pre-loadable from the prep brief (PDF/image import); graph-paper, coordinate-axes, number-line backgrounds.
3. Follow-the-coach on by default, with a visible "Return to coach" button.
4. Private page per student + live thumbnail grid for the coach.
5. Pen grant to one student at a time on the shared page; coach take-back; auto take-back after a timeout. Student ink stays, attributed.
6. Promote a student's page to everyone, names hidden (coach still sees names).
7. Raise hand + three reactions: got it / stuck / slow down.
8. Pause all / lock.
9. End-of-meeting snapshot (PNG/PDF of shared pages + each exit ticket) attached to the coach's session log, after coach review.
10. Typed-math fallback (KaTeX, already a dependency) for students without a stylus — Chromebooks and phones.

**Deferred to v2:** MathLive editor, Desmos snapshot via the existing `screenshot()` type, replay viewer, ruler/protractor, coach templates from the `whiteboards` library, links to mastery records by concept tag, parent view.
**Not planned:** recording, handwriting recognition, simultaneous multi-pen, AI tutor on the board, built-in video.

### 2.2 Architecture

- **Ink:** perfect-freehand → `<canvas>`. Strokes are vectors; never video.
- **Wire format:** writer batches points every ~100 ms on a private Supabase Broadcast channel per meeting. Presence carries who's connected, raised hands, reactions.
- **One writer at a time:** pen holder stored in a coach-controlled row; a Realtime Authorization RLS policy lets only the current holder send stroke messages. No CRDT needed.
- **Late join / reconnect:** client requests state; coach client replies with a snapshot; state checkpointed to the database every 30–60 s.
- **Persistence:** final PNG + full gzipped stroke log (~200 KB per meeting) in a **private** Supabase Storage bucket, referenced from `session_whiteboards` (already has a unique `session_id`).
- **Capacity (verify):** Supabase Pro ≈ 500 messages/s per project with spend cap on. At ~70 messages/s per actively-writing room, that's ~7 rooms writing at the same moment. Cost is negligible; the per-second ceiling is the constraint to watch as cohorts grow. Confirm how fan-out is counted before launch.

### 2.3 Fixes the current schema needs

- `session_whiteboards` RLS joins `bookings.student_user_id` — it assumes one student per meeting. Rewrite against cohort enrollment.
- The same table gives students `FOR ALL` (write). Students get read-only on stored boards; live writing goes through the pen-holder Realtime policy.
- Board access must require an **activated** coach (`coach_onboarding_progress.activated = true`), not just `role = 'tutor'` — anyone can self-register as a coach until MP-M1 S2 lands (gap G9). **S2 Task 5–7 is a hard prerequisite for Track L.**
- Remove the `mathwhiteboard.com` iframes and the `/tutor/whiteboard-test` page.

### 2.4 Safeguarding rules (v1, non-negotiable)

- Boards exist only inside a scheduled cohort meeting. No coach-created boards outside the platform, no direct coach↔student messaging on the board.
- A coach's note on one student's page is visible to admins and saved in the log.
- Coach can delete one student's strokes in one click; deleted content is kept privately for admin review.
- Students draw on the shared page only while holding the pen; anonymous reveal requires the coach to choose what is shown — nothing a student draws is broadcast automatically.
- End-of-meeting snapshot is held until the coach reviews it.
- Archive access: coach of record, admins, and each parent/guardian for **their own child's** private pages only. Shared-page archives are name-hidden.
- Written retention policy for snapshots and stroke logs; parents can request deletion (amended COPPA rule, compliance date April 22, 2026).

### 2.5 Estimate (solo founder + Claude Code)

| Work | Hours |
|---|---|
| Ink engine: pressure, smoothing, pen mode, eraser, undo, colours, backgrounds | 14–20 |
| Live sync: batching, late join, reconnect, presence | 10–14 |
| Pen hand-off: holder row, RLS authorization, take-back | 6–10 |
| Snapshot + stroke log to Storage; `session_whiteboards` RLS rewrite | 6–8 |
| Coach meeting page, student view route, remove iframe stubs | 4–6 |
| Device testing: iPad, Wacom, Chromebook, phone, 7 clients | 8–12 |
| **Total** | **48–70 h** |

Note: the ranked scope in §2.1 (private pages + thumbnail grid, promote, pause) sits at the upper end of this range. At ~15 focused hours per sprint, Liveboard v1 is **3–5 sprints**.

### 2.6 Definition of Done

**Qualitative**
- A coach on an iPad teaches a full 60-minute meeting to 5–6 test students on mixed devices without a reload.
- A student on a managed Chromebook joins by link — no install, no extension — and can answer by typing.
- Pen grant, take-back, pause, and promote-anonymously all work from the coach's thumb reach on iPad.
- A safeguarding reviewer can confirm every rule in §2.4 against the running app.

**Quantitative**
- Stroke latency coach → student p95 < 250 ms on a normal home connection.
- Reconnect after a 10 s network drop restores the full board in < 3 s.
- A client that is not the pen holder cannot send a stroke (RLS test fails closed).
- An unactivated `tutor` account cannot open a board (test).
- No request to `mathwhiteboard.com` anywhere in the app (grep + network check).
- Snapshot + log for a 60-minute meeting < 1 MB in Storage.

---

## 3. Track C — Coach landing pages v1 (`/coaches/[slug]`)

### 3.1 Purpose

A trust artifact and preference signal — **not** a booking endpoint. Placement stays diagnostic-driven; the page resolves "can I pick this coach?" with a soft request, not a direct booking.

### 3.2 Layout (mobile-first; desktop adds a sticky CTA rail)

1. Hero: headshot, name, "Math Coach", one-line position statement, credential chips, CTA "Book a 15-min discovery call".
2. Short intro video (≤ 60 s) or signed quote card.
3. "How I coach" — 80–120 words, first person.
4. Specialties: grade bands, program tiers, curriculum tracks, diagnostic focus.
5. Example session artifact (anonymized prep brief or roadmap excerpt) — shows the method, not just the person.
6. Parent voice: 2–3 quotes tagged by grade and tier, with recorded consent.
7. **Safeguarding & credentials panel:** background check date, mandated-reporter training date, last reference check date, teaching credential (number partially masked).
8. Cohort availability, read live from `coach_schedule_overview`, with: "Placement is set by diagnostic — a discovery call confirms fit."
9. Program pricing anchor, read-only from `src/lib/stripe/programs.ts`.
10. CTAs: "Book a discovery call" (primary, orange) · "Request this coach for my student" (secondary; v2).

Borrow: Outschool's video + structured credentials; Wyzant's work-sample module; Varsity's credential chips. Avoid: hourly rate as hero metric, "hours tutored" counters, "Hire now", personal social links.

### 3.3 Architecture

- **Routing:** ISR — `revalidate = 86400`, `dynamicParams = true`, no `generateStaticParams`. Admin "Publish" calls `revalidatePath` for the slug, `/coaches`, and the sitemap. `/coaches` is already allowlisted in `src/middleware.ts` by prefix, so no middleware change.
- **Data:** new `coach_profiles` table (1:1 with the coach user). Don't extend `users_profile` or the legacy `tutors_profile`. Fields: slug, display name, headline, `bio_md` (published) + `draft_bio_md`, photo path, specialties, grade bands, credentials JSON, years teaching, city/state only, safeguarding dates, `review_status` (draft → pending_review → approved → retired), `published_at`, reviewer.
- **Access:** anon reads only published rows whose coach is activated (security-definer view). Coach may edit only draft fields on their own row; only admin sets `published_at`, slug, or status.
- **Publish invariant:** `published_at` can flip non-null only when the coach is activated **and** holds an approved certification. Enforced in the server action.
- **SEO:** per-page metadata (unique title, description, canonical, `og:type=profile`); JSON-LD `Person` + `worksFor` MathPivot; new `src/app/sitemap.ts` and `src/app/robots.ts` (neither exists today; coordinate with Dec 8 S3-06). Retired coaches return 410 and leave the sitemap.
- **Images:** public `coach-photos` bucket (anon read, admin write), square WebP master, Next `<Image>`. CSP already allows `*.supabase.co`. Fallback: the existing initials gradient — never a stock headshot.
- **CTA v1:** existing `BOOKING_URL` with `?coach=<slug>`. "Request this coach" waits for v2 because cohort capacity isn't enforced server-side yet (gap G6).

### 3.4 Workflow

- **Admin creates (v1):** activated + certified coach → admin "Create public profile" → fills fields, uploads photo, sets safeguarding dates → publish.
- **Coach self-serve (v2):** coach edits draft at `/tutor/profile` → "Submit for review" → admin side-by-side diff → approve and publish, or request changes.

### 3.5 Launch gate (hard)

No `/coaches/[slug]` page ships for a coach until:
- safeguarding dates are real and admin-entered,
- at least one admin-approved, PII-scrubbed session artifact is live,
- the testimonial consent template is approved.

A half-filled page is worse than the current placeholder. **No coach meets this today**; Nigussie is not activated.

### 3.6 Estimate

- v1 (migration + RLS + view, photo bucket, page with ISR + revalidate, metadata, JSON-LD, sitemap/robots, admin create/publish UI, initials fallback): **28–36 h**.
- v2 (coach self-serve draft editor, review queue + emails, request-this-coach, 410 retirement, OG image generation): **10–14 h**.

(The two engineering briefs disagreed — 12–18 h vs 28–36 h for v1. The higher figure includes the admin UI, photo upload, and sitemap work that the lower one left out; plan on it.)

### 3.7 Definition of Done

**Qualitative**
- A parent can answer "who is this coach, are they safe, are they qualified, can my child get them" in under a minute on a phone.
- Nothing on the page was written by the coach without admin review.
- No application-essay text, email, phone, exact location, or availability window appears anywhere public.

**Quantitative**
- Each published coach URL: unique `<title>`, canonical, valid JSON-LD (validator passes).
- Sitemap lists only published, activated coaches.
- Publish → live page < 5 s (on-demand revalidation).
- An unpublished or unactivated coach's slug returns 404; a retired one returns 410.
- Lighthouse mobile: Accessibility ≥ 90, Performance ≥ 80.

---

## 4. Prerequisites and sequencing

| Order | Work | Why first |
|---|---|---|
| Now (done) | Hotfix `0036`: no application essays on the public roster | Latent PII exposure |
| Before Dec 28 | Hide "Whiteboards" nav; verify the Desmos API key | Third-party board + possible demo key in production |
| Dec 15–27 | MP-M1 S2 Tasks 1–3 and 5–7 (student provisioning, coach-role lockdown) | Clinic→year-round conversions; Liveboard's access rules depend on activation, not role |
| Jan 19 → | **Track L** Liveboard v1 (3–5 sprints) | Delivery quality for every meeting |
| After first coach activated | **Track C** Coach pages v1 (2–3 sprints) | Launch gate §3.5 |
| Later | Liveboard v2, Coach pages v2 | |

**Combined v1 effort:** ~76–106 h ≈ 5–7 sprints at 15 focused hours each.

---

## 5. Open items to verify before committing

- Desmos: is `src/lib/desmos/index.ts:229` the public demo key? If so, apply for a production key.
- Supabase Realtime: confirm messages/s limits and how fan-out per subscriber is counted (Pro plan).
- US safeguarding rules for minors in online group instruction (research cited mostly UK sources): COPPA retention/security program, state law, and whether any school contracts bring FERPA in.
- School content filters: whether common district filters block our domain or WebSockets on managed Chromebooks.

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01Qjoh5TNLXgQyXHU7KQUouF
