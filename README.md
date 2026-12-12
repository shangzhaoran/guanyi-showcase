# Guanyi （观己）

**See yourself clearly, focus gently.**

Guanyi is a mobile app that helps students notice screen use, keep a focus
commitment, and build a steadier daily rhythm — without judgment, public
shaming, or hard lock-outs. The frontend is an Android APK; the web side is a
password-protected backend admin, so this repository is the public showcase
with real app screenshots (synthetic demo data only).

Built by a computer-application-technology graduate student and tested with
real students on a deployed cloud server.

## The problem

Students know they scroll too much, but most tools either only count minutes
or punish them with blocking. Guanyi takes a third path: make use visible,
let the student set their own focus contract, reward keeping it, and reflect
with a companion instead of a scoreboard.

## Core loop

1. **Observe** — Today's screen time, night use, and app categories.
2. **Commit** — Set a 15–180 minute focus plan, optionally stake commitment
   coins, choose relaxed / standard / strict mode and a whitelist.
3. **Focus** — A countdown session with gentle reminders. Leaving briefly is
   tolerated; repeated or long distractions end the session.
4. **Together** — Peer study rooms with masked aliases and shared progress,
   while health records, questionnaire answers, balances, and app details
   stay private.
5. **Reflect** — Daily state check-in, companion feedback, weekly and
   monthly reports.
6. **Grow** — A 20-level companion pet （饭团） that grows with completed
   study, records, and care.

## Screenshots

| Today hub | Focus plan | Whitelist policy |
| --- | --- | --- |
| ![Today hub](assets/screenshots/01-today-home.png) | ![Focus plan setup](assets/screenshots/02-focus-plan-setup.png) | ![Whitelist selection](assets/screenshots/03-whitelist-selection.png) |

| Active session | Peer study room | Scene adaptation |
| --- | --- | --- |
| ![Active focus session](assets/screenshots/04-active-focus-session.png) | ![Peer study room](assets/screenshots/05-peer-study-room.png) | ![Scene adaptation](assets/screenshots/06-scene-adaptation.png) |

| Daily feedback | Companion pet | Monthly report |
| --- | --- | --- |
| ![Daily feedback coach](assets/screenshots/07-daily-feedback-coach.png) | ![Companion pet](assets/screenshots/08-companion-pet.png) | ![Monthly report](assets/screenshots/09-monthly-report.png) |

| Report center | Assessment | Cognitive training |
| --- | --- | --- |
| ![Report center](assets/screenshots/10-report-center.png) | ![Assessment onboarding](assets/screenshots/11-assessment-onboarding.png) | ![Cognitive training](assets/screenshots/12-cognitive-training.png) |

| Privacy leaderboard | Teacher class view |
| --- | --- |
| ![Privacy leaderboard](assets/screenshots/13-privacy-leaderboard.png) | ![Teacher class view](assets/screenshots/14-teacher-class-view.png) |

Full inventory and privacy checks: [assets/screenshots/README.md](assets/screenshots/README.md)

## How it works

- **Android client** — Kotlin / Jetpack Compose, WorkManager, Health Connect.
  Version v2.0.2. A foreground blocker service watches focus sessions;
  an offline idempotent queue syncs important operations when connectivity
  returns.
- **Backend** — Django + Django REST Framework + SimpleJWT + SQLite,
  deployed on a cloud server. Server-side whitelist validation, focus
  contract rules (`focus-v3`), distraction handling (`episode-or-v2`:
  first 3 leaves get gentle reminders, a continuous leave of 10s+ or the
  4th leave ends the session), scheduled weekly/monthly report archiving.
- **Whitelist rewards** — No whitelist: 100% reward; music only: 90%;
  including study tools: 85%. Games, QQ, WeChat, and general browsers
  cannot be whitelisted.
- **Privacy by design** — Leaderboards show masked aliases and hide other
  students' balances. The teacher class view only shows de-identified
  trends for explicitly authorized classes; mood, sleep, HRV, questionnaire
  answers, private notes, and wallet details are never shown to teachers
  or peers by default.

## AI, honestly

- The daily companion feedback currently runs a deterministic offline
  fallback in production (no LLM API key configured there) — screenshot 07
  shows that real state, labelled as offline.
- Personalization tiers are driven by a rule engine (`support-v2.1`).
- An editable AI study-plan-and-reflect flow exists in an isolated branch
  prototype and is not yet merged into the main line.
- The longer-term direction is an Observe → Analyze → Recommend → Act →
  Reflect agent loop. That is a roadmap item, not a shipped claim.

## Trial snapshot

Historical production snapshot, 2026-12-02, small-scale trial only:
21 authenticated accounts, 16 identifiable student accounts, 248 plans
(166 completed), 64 weekly reports, 21 monthly reports.

## Status

- Android app deployed and in student testing; backend admin is
  password-protected and intentionally not linked publicly.
- This showcase repository contains documentation and screenshots only —
  no production code, database, credentials, or real student data.
- Demo video: to be recorded with synthetic data.

## Roadmap

- Record a 60–90s demo with synthetic accounts.
- Merge the study-coach plan-and-reflect prototype after review.
- Configure an LLM coach in a test environment and compare it with the
  offline fallback before any production rollout.
