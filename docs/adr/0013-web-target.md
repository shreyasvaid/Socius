# ADR 0013: Web as a first-class target of the Expo app

| | |
|---|---|
| **Status** | Proposed |
| **Date** | 2026-12-12 |
| **Deciders** | Shreyas Vaid |
| **Supersedes** | — |
| **Superseded by** | — |

## Context
ADR-0002 chose React Native with Expo for iOS and Android. A web version would let anyone try Socius from a link (recruiters, new testers) without TestFlight, an Apple Developer account or App Store review, and lets every tester get a fix as soon as it is deployed. It also avoids the riskiest part of the auth choice (ADR-0012): native sign-in.

The game depends on notifications: the daily check-in reminder (PRD FR-16) and "results are in" (FR-19). Expo Push doesn't cover web. Web Push on iPhone works only for a site the user has added to the home screen.

## Options considered
1. **Mobile only** (ADR-0002 as written): reliable push; testers need TestFlight or a dev build, and a demo needs a phone.
2. **A separate web app first (for example Next.js), the native app later**: the best web experience; two UI codebases, and the first is rewritten when mobile arrives.
3. **The same Expo app built for web, iOS and Android**: one codebase; Expo Router builds for web already. React Native components feel less like a website than a purpose-built one, and some native modules have no web version.

## Decision (proposed)
Option 3. ADR-0002 still holds; this adds web as a target.
- Web, iOS and Android build from `apps/mobile` (the folder keeps its name). Web is built and tested first because its loop is fastest; every screen must also work on iOS.
- Web is used for development, demos and recruiters. It has **no notifications in v0.1**. The four-week trial (engine design G1) runs on iPhone dev builds, or TestFlight once the developer account is bought, so reminders and results reach testers.
- Web Push, or email for web users, needs its own spec later.
- The web build is a static export served from a free static host, chosen when it is first deployed. The API allows that origin with CORS.

## Consequences
- The PRD's G5 becomes web, iOS and Android from one codebase.
- Every screen is checked on web and on iOS; a native-only module needs a web fallback or a platform check.
- The API gains a CORS allowlist (local Expo web, the deployed web origin).
- A web-only tester gets no reminders and may miss a deadline; the trial uses phones for this reason.
- Signing in on web and native are different flows; both are verified in the ADR-0012 spike.
