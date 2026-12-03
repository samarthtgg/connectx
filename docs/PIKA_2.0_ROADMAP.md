# ConnectX 2.0 — Pika Upgrade Roadmap

**Status:** In progress  
**Working branch:** `feature/pika-2.0`  
**Baseline:** Current `main` branch; production aliases remain untouched until reviewed and approved.

## Release goal

Make ConnectX feel like a dependable, fast, polished messaging app. Pika is a quality-led major release: improve the existing experience first, then add features where they can be implemented and tested without destabilizing core chat.

## Current repository baseline (checked 2026-12-03)

- Web app lives in `connectx-app/`, built with Next.js 16.4.3, React 19.3.0, TypeScript 5 and Supabase JS.
- App routes include home, chat preview, account recovery, privacy and puppy settings; the main page and global stylesheet are substantial files and need careful incremental changes.
- Existing feature surface includes ConnectX Puppy and ConnectX Intelligence data.
- Package version is currently `0.1.1`; no Pika 2.0 release has been published.
- The changelog's latest documented quality run is from 2026-11-26. Re-run checks against this branch before claiming current build or runtime health.
- Production currently uses two Vercel aliases. Do not promote Pika or alter production aliases before preview and regression testing.
- No verified Android production-signed release artifact is recorded.

## Workstreams

### P0 — Baseline, bugs, and release safety
- Capture current route, feature, environment, and deployment baseline.
- Reproduce reported bugs and classify them by severity, affected flow, and regression risk.
- Audit auth/session lifecycle, message send/receive, realtime subscriptions, loading/error/empty states, media uploads, friend requests, profile discovery, groups, settings, and mobile navigation.
- Check Supabase schema, RLS policies, storage policies, and client/server boundaries before changing backend behavior.
- Run lint, TypeScript/build, dependency/security checks, and existing GitHub Actions; add targeted regression checks where feasible.
- Fix confirmed critical/high-impact issues first. Never claim a fix without a reproducible check.

### P1 — Performance and smoothness
- Measure and reduce startup, route transition, chat-list, and conversation loading work.
- Avoid redundant Supabase requests and duplicate realtime subscriptions; clean up subscriptions and timers correctly.
- Improve list rendering and scroll behavior without breaking message ordering, unread state, or latest-message positioning.
- Use lightweight, purposeful motion; respect reduced-motion preferences and avoid animations that delay taps or drain battery.
- Keep media previews, image/video loading, and temporary-file cleanup predictable.

### P2 — UI polish
- Establish consistent spacing, typography, colors, surfaces, icons, and touch targets.
- Refine dark mode and responsive layouts across home, chat, profile, groups, and settings.
- Improve feedback for send, reply, forward, delete, upload, network failure, and loading states.
- Preserve familiar workflows; redesign only where evidence shows friction.

### P3 — Feature enhancement
- Review current feature inventory and parity before expanding.
- Prioritize chat search, message actions, pinned/archived/unread handling, chat themes, disappearing messages, group controls, profile/discovery, and ConnectX Intelligence improvements.
- Each feature needs a clear scope, data/security review, UI state handling, and acceptance test.
- Avoid paid APIs or services; preserve the project's free-tier constraint.

### P4 — Release and rollout
- Test login/signup/recovery, friend requests, direct messaging, realtime updates, media, profile, groups, settings, privacy, and offline/error recovery.
- Check both production aliases and Android browser/PWA behavior after a preview is validated.
- Verify performance and accessibility basics, security review, and owner-run real-device smoke tests.
- Update changelog and release notes only with verified work. Publish Pika 2.0 only after release gates pass.

## Acceptance gates

- No known P0 blocker in authentication, message delivery, data access, or app startup.
- Lint, TypeScript, production build, and configured CI pass on the release candidate.
- Core flows pass on mobile-sized screens and real Android device testing.
- No new paid dependency or leaked secret.
- RLS/storage permissions are reviewed for every backend/data change.
- Both deployment aliases point to the same approved READY production release only after owner approval.
- All known limitations and outstanding release checks are clearly documented.

## Working rule

Work on `feature/pika-2.0`; keep `main` and production aliases unchanged until a tested, reviewable release candidate is ready. Prefer small, reversible changes backed by evidence over sweeping rewrites.
