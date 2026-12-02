# Handoff: continuing the Rabb.ai production transformation

Written 2 December 2026 so work can continue from a different Claude account on the same repository (NinadSaili/rabb-ai). Read `AGENTS.md` first. It holds the non negotiable rules and is loaded every session through `CLAUDE.md`.

## Repository state (verified 2 December 2026)

| Item | Value |
| --- | --- |
| Working branch | `claude/happy-einstein-l8jooj` |
| Branch head before this file | `19c52ac` |
| `main` | `f82a29e`, the squash merge of PR #1 |
| PR #1 | Merged on 19 November 2026 at branch head `318279d`. No PR is open now. |
| Commits not on `main` | `ea4bf0b` (phase 1), `0848358` (phase 2), `19c52ac` (e2e fix), plus this file |

Because PR #1 was squash merged, `git log main..branch` shows 38 commits although only the three above (and this file) carry new content. To continue safely, create a fresh branch from `origin/main`, cherry pick those commits in order, push, and open a new PR. Do not merge `main` into the old branch and do not force push.

CI on `19c52ac`: `ci` (node, database, functions, android-logic, secrets-scan) passes. The `android-apk` build and emulator journey passed on the phase 2 commit (`0848358`, run 44759261040). The later `android-smoke` run on `19c52ac` failed because the runner could not download the emulator system image. That is infrastructure, not code.

## What has been built

1. Foundation (sessions 1 and 2, as far as the environment allowed): pnpm monorepo, bare React Native 0.88 with New Architecture and Hermes, Expo Modules API only for the native module `apps/mobile/modules/rabb-blocking`, Supabase schema with 25 tables and 100 explicit RLS policies, Edge Function router, ritual engine and schedule packages, Android tiered blocking design (Tier 0 reminders, Tier 1 usage detection with block screen, Tier 2 accessibility flagged off), iOS Screen Time scaffolding, docs, risk register R1 to R32.
2. Demo build: `DEMO_MODE=1` compile time guard that keeps fixtures out of release bundles (`scripts/check-release-bundle.sh`), everything labelled as simulated, a Jest journey test and a Maestro emulator journey.
3. CI repairs: Supabase CLI pinned to 3.1.0 with the setup action pinned by SHA, one gitleaks fingerprint exception for a historical test fixture, job scoped permissions.
4. Phase 1 (design system): palette tokens with accessible colour roles, 20 contrast assertions per mode, new components (Icon, ProgressRing, StreakCard, WeekStrip, MilestoneBadge, ListRow, Chip), `docs/DESIGN_SYSTEM.md`.
5. Phase 2 (shell): five tabs Home, Read, Pray, Journey, Profile; launcher label "Rabb.ai" on Android and iOS (the `applicationId` and the internal component name `RabbApp` are unchanged on purpose); deep links `rabbai://ritual` and `rabbai://privacy` handled after onboarding only; redesigned Welcome with "How it works"; Learn, tutor and paywall unreachable behind `features.premiumUi` in `apps/mobile/src/config.ts` (code and tests kept); emulator run now saves screenshots to the `emulator-smoke-results` artifact.

## Product and design decisions already made

- Visual direction: warm and peaceful, audience 16 to 30, balanced gamification, light mode default with dark mode.
- Palette: ivory `#F7F4EC`, sage `#87977A`, muted olive `#B1B99A`, soft gold `#D8B875`, deep charcoal `#292B26`, warm grey `#77766F`. Raw sage, gold and warm grey fail WCAG AA as text on ivory, so text and icons use derived roles (`accentText`, `textMuted`, `onAccent`, `onHighlight`). Do not use the raw colours as text.
- Gamification: rings, week strips, gold milestones. A missed day is a neutral dashed outline. No guilt or loss copy. Achievements are derived from stored completion history, never from a local flag.
- MVP scope: daily core free. No AI tutoring, payments, subscriptions or advanced analytics in the MVP.
- Keep the `DEMO MODE` banner and every "simulated" label until the matching feature is implemented and verified. Do not claim app blocking works until it is tested on a physical device. No fake installed apps, no invented scripture.
- Never merge to `main` directly, never rewrite history, never commit secrets, do not weaken RLS.

## Plan for the remaining phases

Each phase: lint, typecheck, relevant tests, `pnpm check:release-bundle`, small conventional commits, push, confirm CI, report.

| Phase | Scope | First tasks |
| --- | --- | --- |
| 3 | Home and ritual restyle | Progress ring and streak card on Home with one clear call to action; restyle Scripture, Prayer, Timer and Completion with the new components; screenshot steps for each ritual screen |
| 4 | Bible reader and prayer | Needs a licensed translation and an import script (see open inputs); chapter reader with attribution; prayer tab with a private journal (never in analytics, logs, Sentry or AI prompts) |
| 5 | Journey | Replace the Habits screen with StreakCard, WeekStrip and derived milestones; encouraging copy only; optional achievements schema with RLS and pgTAP tests |
| 6 | Profile and settings | Edit schedules, sync preferences to Supabase, wire local reminders (Notifee code exists in `features/notifications` but is not wired), delete account, privacy |
| 7 | Android enforcement | 7a hardening: native bypass hold, branded block screen, watchdog foreground service risk, windows registered only 7 days ahead; 7b physical device test campaign across OEMs |
| 8 | Release hardening | Hosted Supabase, signing, manifest permission cleanup, privacy and age decisions, store listing material |

## Open inputs needed from the owner

- Licensed Bible translation and verification of its licence from the primary source. `docs/SCRIPTURE_LICENSING.md` lists every translation as UNVERIFIED. The sandbox could not reach berean.bible, bereanbible.com, ebible.org or worldenglish.bible; allow those hosts or confirm the licence manually.
- Supabase project URL and anon key (promised once the app is ready). Never commit them; the app reads them from build time env.
- Minimum age, 13 or 16, and whether email confirmation is on.
- Brand assets (icon and wordmark) or permission to create simple ones.
- Physical Android devices for phase 7b. Nothing about real blocking is verified on hardware yet.

## Known issues to carry forward

- Journey screen still shows the old Habits layout. Its caption is one combined text node, so Maestro needs a regex (`Current streak.*`) or a different anchor. The tab tour now waits for "This week".
- Settings and preferences are device only, not synced to Supabase. No achievements schema or UI exists.
- Deep link `rabbai://privacy` is ignored before onboarding finishes by design.
- iOS display name changed in `Info.plist` but iOS was never built in this environment.
- Play policy pages on support.google.com were unreachable from the sandbox, so accessibility service and permission declarations are documented from memory in `docs/ANDROID_BLOCKING.md` and need review before any Play submission.

## Environment quirks learned

- `gh` GraphQL is refused. Use `gh api` REST. Workflow dispatch, rerun and cancel return 403, and artifact downloads are blocked, so screenshots must be viewed in the GitHub Actions UI.
- `android-apk` ignores changes under `apps/mobile/e2e/**`; those trigger `android-smoke`, which reuses the newest APK artifact. Emulator image downloads occasionally fail; a new push is the only way to retry.
- Mobile tests use RNTL 14 (async `render`, `findBy*`). Dynamic imports are not allowed in Jest here. Clear the QueryClient in `afterEach` so Jest exits.
- Resume commands:

```bash
git fetch origin
git switch -c claude/phase-3 origin/main
git cherry-pick ea4bf0b 0848358 19c52ac
pnpm install
pnpm lint && pnpm typecheck && pnpm --filter @rabb/mobile test && pnpm check:release-bundle
```

## Prompt to paste into the new session

> Read AGENTS.md and docs/HANDOFF.md in NinadSaili/rabb-ai. Create a fresh branch from origin/main, cherry pick ea4bf0b, 0848358 and 19c52ac, confirm lint, typecheck and tests pass, then proceed with Phase 3 as described in the handoff. Work only on that branch, push each validated phase, never merge to main, never commit secrets, and report after each phase.
