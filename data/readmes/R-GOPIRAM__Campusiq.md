# CampusIQ

A college companion that turns scattered timetables, attendance records and marksheets into one clear picture of student life, with Gemma AI you can run in the cloud or on your own Mac.

## Table of contents

- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
- [License](#license)

## Overview

Every semester starts the same way: a timetable as a blurry photo in a group chat, attendance tracked in your head, and an SGPA you only find out about when results drop. College apps are usually built for the institution, not the student.

CampusIQ is built the other way round. It connects the class you need to attend, the attendance target you want to hold, and the grades you are working toward. It answers the questions students actually ask:

- "Can I skip tomorrow's lab?"
- "How many classes do I need to get back to 75%?"
- "What do I need in the externals to hit an 8.5?"
- "Can you just read my timetable screenshot and set everything up?"

You can add information by hand, or let Gemma prepare an import from a photo. Every row is shown for review before anything is saved.

The project took 3rd place at Hacktoberfest 2026.

**No backend, no account, no bundled AI key.** Every build is self-contained. Your data stays on your device, and AI only runs when you add your own Google key or connect your own Mac running Ollama.

The app is written in TypeScript with Expo and React Native, and runs on iOS, Android and the web. Tests use mocked AI, so they need no API quota.

## Installation

Builds are published on the [latest release](https://github.com/priyanshusharan-cmd/campusiq/releases/latest) page. Every release is built automatically on GitHub's runners by the [Release workflow](.github/workflows/release.yml), straight from the source in this repository.

| Platform | How to install |
| :--- | :--- |
| Android | Download the `.apk` from the [latest release](https://github.com/priyanshusharan-cmd/campusiq/releases/latest), open it and allow *install unknown apps*. Updates install over the top and keep your data. |
| iPhone / iPad | Download the unsigned `.ipa` and install it with [AltStore](https://altstore.io) or [Sideloadly](https://sideloadly.io) using your Apple ID. |
| Web | Open [priyanshusharan-cmd.github.io/campusiq](https://priyanshusharan-cmd.github.io/campusiq); no install is needed. You can also self-host the `web.zip` from any release on any static host. |

## Usage

New to the app? Read the [user manual](docs/USER_MANUAL.md). The [privacy policy](docs/PRIVACY_POLICY.md) explains how data is handled.

| Area | What you can do |
| :--- | :--- |
| Home | Check academic stats, open your core tools and see today's classes at a glance, with a time-of-day greeting. |
| Timetable | Organize Monday to Sunday schedules, lecture and lab slots, rooms, weekly classes and dated extra classes. |
| Subjects and Classes | Keep course details together and browse classes grouped by subject in the Academic Hub. |
| Attendance | Track present, absent, cancelled and holiday records, and inspect subject-level theory and lab attendance against your targets. |
| SGPA and CGPA | Maintain semester scorecards with course codes, credits, marks and grade points, and track cumulative progress. |
| Grade forecasting | Explore assessment components, subject goals, score projections and each course's effect on SGPA. |
| AI assistance | Ask academic questions, attach a timetable or marksheet and prepare supported app changes with conversation context. |
| Assignments and exams | Track deadlines and exams with due-date urgency, countdowns and supported device reminders. |
| Exports | Generate reports and share them through supported print, download and share flows. |
| Personalization | Choose light or dark appearance, course colors and icons, and college timings. |

Screenshots of the app are in the [hacktoberfest-screenshots](hacktoberfest-screenshots) folder. They show example records and the app state when captured. The marks and attendance shown are not benchmark results or guaranteed outcomes.

## License

MIT. See [LICENSE](LICENSE).
