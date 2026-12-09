# SPRINT MP-M1 S1.5 — Framework Hygiene

**Window:** < 1 business day (3 tasks, ~1 hour of coding).
**Precedes:** S2.
**Status:** approved for execution 2026-12-08.
**Owner:** Eddy Mkwambe.
**Workflow:** Claude Chat (this doc) → Claude Code (terminal) → Eddy (verify + deploy).

---

## Intention

Clear every build-log warning so future sprints don't bury real errors in noise. Three Next 16 / Sentry deprecation warnings have been surfaced on every deploy since S1 shipped. They are not causing failures today, but each will become a failure in a future upgrade. Fix them together as a single small hygiene sprint, not scattered one-offs.

## Context Claude Code must read first

- `src/middleware.ts` — current middleware file, due to be renamed.
- `src/instrumentation-client.ts` or `.js` if it exists; otherwise absent — needs the Sentry hook export.
- `next.config.ts` or `next.config.js` — Sentry wrapping.
- `src/app/layout.tsx` — root layout, where `metadataBase` goes.
- `docs/SPRINT-MP-M1-MASTER.md` for global constraints.
- `.claude/CLAUDE.md` for project rules.

## Decisions anchoring the sprint

| # | Decision | Value |
|---|---|---|
| H1 | Site origin for `metadataBase` | `https://www.mathpivot.com` (prod). Local dev gets `http://localhost:3000` via `NEXT_PUBLIC_APP_URL` fallback. |
| H2 | Proxy file location | `src/proxy.ts` (Next 16 convention). Content identical to current `middleware.ts`. |
| H3 | Sentry hook file | `src/instrumentation-client.ts` (TypeScript, not .js, to match the rest of the project). |

## Tasks

### Task 1 — Sentry `onRouterTransitionStart` hook

Create `src/instrumentation-client.ts` if it does not exist. Export:

```ts
import * as Sentry from "@sentry/nextjs";

export const onRouterTransitionStart = Sentry.captureRouterTransitionStart;
```

If the file already exists with other Sentry setup (e.g. `Sentry.init(…)`), add the export alongside. Do not remove any existing Sentry setup.

### Task 2 — Rename `src/middleware.ts` → `src/proxy.ts`

Next 16 deprecates the `middleware` file-convention in favour of `proxy`. The function signature and matcher config are identical; only the filename changes.

Steps:

1. `git mv src/middleware.ts src/proxy.ts`.
2. Open the new `src/proxy.ts` and confirm the exported function is renamed from `middleware` to the Next 16 convention (check Next 16's migration doc — the function name may also need to be `proxy`, not `middleware`; if the build warns about the function name after the rename, correct it).
3. Verify the `export const config = { matcher: [...] }` still works — it should, Next 16 kept the config shape identical.
4. If there are any **imports** of `./middleware` anywhere in `src/` (there probably aren't, but check), update them.

### Task 3 — `metadataBase` in root layout

Open `src/app/layout.tsx`. Find the `export const metadata: Metadata = { … }` (or `generateMetadata`) block. Add:

```ts
metadataBase: new URL(
  process.env.NEXT_PUBLIC_APP_URL ?? "https://www.mathpivot.com",
),
```

This resolves social preview image URLs against the correct origin instead of `localhost`. The env fallback lets local dev continue to work without setting an explicit base.

### Task 4 — Verify silent

After all three edits:

```powershell
NODE_ENV=production npm run build
```

The three warnings must be gone from the build log:
- No `[@sentry/nextjs] ACTION REQUIRED …`
- No `⚠ The "middleware" file convention is deprecated …`
- No `⚠ metadataBase property in metadata export is not set …`

Standard commit discipline from the master doc applies: one commit per task, type-check gate before commit, memory-gated tests above 3 GB available.

## Definition of Done — qualitative

- `NODE_ENV=production npm run build` runs completely clean — none of the three named warnings appear anywhere in the output.
- `src/middleware.ts` no longer exists; its logic lives in `src/proxy.ts` with identical behavior.
- An opened email/Slack/LinkedIn share of any `/pricing`, `/`, or `/for/[persona]` page resolves `og:image` against `https://www.mathpivot.com` (not `localhost`).
- A production page navigation produces a Sentry trace that includes the route-transition span (verifiable in Sentry Dashboard → Performance → latest transaction).

## Definition of Done — quantitative

- `grep -r "⚠" <build-log>` returns **0** matches for the three warning phrases.
- `test -f src/proxy.ts && ! test -f src/middleware.ts` returns 0 exit code.
- `grep "onRouterTransitionStart" src/instrumentation-client.ts` returns 1 match.
- `grep "metadataBase" src/app/layout.tsx` returns 1 match.
- `NODE_ENV=production npm run build` exit 0.
- `npx jest --selectProjects unit` exit 0.
- `npx tsc --noEmit` exit 0.

## Claude Code execution prompt

```
Execute Sprint S1.5 from
C:\Users\HP\Documents\mathpivot\docs\SPRINT-MP-M1-S1_5-FRAMEWORK-HYGIENE.md.

Read the master doc at
C:\Users\HP\Documents\mathpivot\docs\SPRINT-MP-M1-MASTER.md
for global constraints. Treat decisions D1–D9 of the amended master as
still frozen; they were not changed by this sprint.

Discovery pass before any edit:
  1. Report whether src/instrumentation-client.ts exists, and if so, its
     current contents.
  2. Report the current src/middleware.ts: matcher shape, exported
     function name and signature.
  3. Report how src/app/layout.tsx currently builds its `metadata`
     export (static `metadata` object vs `generateMetadata` function,
     and whether `metadataBase` is already set anywhere).
  4. Confirm NEXT_PUBLIC_APP_URL exists as an env var in .env.local
     and in Vercel Production. If not in Vercel, flag it — do not
     edit Vercel yourself.

Stop and wait for Eddy's "proceed" before editing.

After each task: run the gated build + type check + unit tests,
commit, report. Stop before the next task. Do NOT run `vercel`.

Standard constraints from the master doc apply unchanged.

When Task 4 confirms the three warnings are gone from the build log,
report "S1.5 complete" and stop. Eddy will deploy and verify before
S2 begins.
```

## Change log

- 2026-12-08 — drafted. Three warnings scoped: Sentry hook, middleware→proxy, metadataBase.

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01Qjoh5TNLXgQyXHU7KQUouF
