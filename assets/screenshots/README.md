# Screenshot Inventory and Capture Checklist

All screenshots in this directory are authentic, non-sensitive captures from the Guanyi (`观己`) Android v2.0 application (1080 x 2200 px), verified to contain only synthetic or default demonstration data and zero real student identities, credentials, or production records.

## Curated Assets Included

| File | Feature Category | Screen Shown | Source & Privacy Check |
| --- | --- | --- | --- |
| `01-today-home.png` | Home Screen | `今日观己` (Today Hub) | Synthetic demo metrics (`0.1h`, `学习与工具`); no PII |
| `02-focus-plan-setup.png` | Focus Contract Setup | `个人自习计划` (Duration, Stake, Mode, Whitelist) | Clean configuration state (`25 min`, `10 coins`, Standard); no PII |
| `03-whitelist-selection.png` | Allowlist Policy | `允许应用清单` (Reward Factors & Blocked Categories) | Transparent `100% / 90% / 85%` policy sheet; no PII |
| `04-active-focus-session.png` | Active Focus Session | `计划进行中` (Countdown Timer `00:24:57`) | Live focus countdown with abort option; no PII |
| `05-peer-study-room.png` | Peer Study Rooms | `同伴自习室` (Privacy Rule & Room Join/Create) | Blank join/create state with rule disclosure; no PII |
| `06-scene-adaptation.png` | Focus Monitoring & Scenes | `场景节奏适配` (Study / Self-Study / Sleep Modes) | Scene toggles and elastic relax slider; no PII |
| `07-daily-feedback-coach.png` | AI Coach & Feedback | `今日反馈` (Mood Slider, Companion Card, 7-Day Bars) | Shows authentic offline AI coach fallback (`饭团`); no PII |
| `08-companion-pet.png` | Rewards & Gamification | `养成成长` (`饭团 Lv.1` Companion Pet & Feed Controls) | Default starter pet (`300` coins); no PII |
| `09-monthly-report.png` | Periodic Reports | `历史报告详情` (Monthly Review KPIs & Trend Sparkline) | Synthetic test summary (`2.1h`, `7.3h`, `100%`); no PII |
| `10-report-center.png` | Report Scheduling | `报告中心` (Weekly/Monthly Toggles & Reminder Hour) | Schedule settings (`20:00`); no PII |
| `11-assessment-onboarding.png` | Personal Assessment | `了解近期的你` (20-Item Non-Clinical Questionnaire v2) | Step 1/5 item state; no PII |
| `12-cognitive-training.png` | Regulation & Training | `注意力训练` (Attention Grid & Impulse Go/No-Go) | Zero-score clean practice UI; no PII |
| `13-privacy-leaderboard.png` | Privacy Leaderboard | `成长榜` (Masked Aliases & Hidden Balances) | Default masked entries (`同同学`, balances hidden); no PII |
| `14-teacher-class-view.png` | Teacher Class View | `班级陪伴视图` (Privacy-Scoped Class Trends) | Explicit demo class (`2026级示范一班`, `演同学`); no real student PII |

## Missing Visual Captures (Recommended Before Public Event Submission)

The following states are implemented in code (or in the isolated Study Coach branch) but do not yet have clean screenshots in this archive:

1. **Populated Peer Study Room (`StudyRoomScreen`)**: Capture a live room with 2–3 synthetic demo accounts showing masked aliases, companion avatars, and individual progress bars.
2. **Episode-OR Warning & Post-Session Settlement (`ContractScreen`)**: Capture (a) one gentle distraction reminder overlay/notification and (b) the post-session settlement confirmation showing refunded stake and rewarded coins.
3. **Study Coach Plan-and-Reflect Screen (`StudyCoachScreen`, isolated branch)**: Capture the editable 1–4 step study plan card and post-session reflection flow (`DONE` / `PARTIAL` / `STUCK`) from the `habiet-study-coach` branch using synthetic study goals.
4. **Live Online Coach Suggestion (Optional)**: If a test environment configures a temporary DeepSeek API key with synthetic usage inputs, capture one live LLM-generated coach card to contrast alongside `07-daily-feedback-coach.png`.

## Capture Guidelines

- Always run against a local or isolated demo database with synthetic accounts only.
- Never capture real student names, student IDs, room invite codes from live cohorts, or server IP addresses.
- Keep `1080 x 2200` (or `9:19.5` / `9:20`) portrait aspect ratio and light-mode warm cream theme for visual consistency.
