# Saath — first draft (clickable prototype)

**Meet. Match. Play. Watch. Connect.**

Saath (working name) is a free, verified-only dating app concept for India. People get to know each other through games, movies and video dates instead of endless swiping.

This repository holds the **first draft**: a single-file, clickable prototype of the app's main flows. It runs in any browser and needs no build step.

## Screens

![Saath UI, light mode](screenshots/saath-ui-overview.png)

![Saath UI, dark mode](screenshots/saath-ui-overview-dark.png)

## Live demo

Open `index.html` in a browser, or visit the GitHub Pages link once Pages is enabled for this repository.

Demo phone code: **123456**

## What you can try

- **Sign-up:** mobile number and code, an 18+ date-of-birth check, a simulated selfie liveness check, then name, intention and interests
- **Discover:** profile cards with "Common ground" built from shared interests, like or pass, and a match screen
- **Chat:** suggested openers that are never sent until you tap Send, plus report and block
- **Play together:** This or That, Tic-Tac-Toe and Two Truths and a Lie, each ending with a conversation starter
- **Video dates:** a call screen with on-device filters, and a Watch Together room with free-to-share films (public domain and Creative Commons)
- **Profile:** privacy switches, break mode, a safety centre and account deletion

## What is simulated

Profiles, chat replies, the selfie check and video calls are samples. The production design uses React Native (Expo), Supabase/PostgreSQL in AWS Mumbai, LiveKit for video and a liveness/face-match provider for verification.

## Principles

- 100% free: no subscriptions, boosts or paid visibility
- Verified people only, with the badge showing the level actually passed
- No selling of personal data; Watch Together uses only licensed or free-to-share content
- Safety first: report and block everywhere, exact location never shared

## Roadmap

1. Planning and architecture (done)
2. Brand and UI/UX design
3. Auth, verification and profiles
4. Discovery and matching
5. Real-time messaging
6. Multiplayer games
7. Watch Together
8. Video calls and filters
9. AI assistant
10. Safety, moderation and admin
11. Testing and security audit
12. Play Store launch
