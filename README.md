<div align="center">

# Sena 🌸

**A personal, mobile-first life-tracking PWA with a glassy, iOS-style widget home.**

Calendar, health, reading, and a daily journal in one place, installed on the iPhone home screen.

![Sena home screen: light theme, widgets, dark theme](docs/screenshots/hero.png)

</div>

> All data in the screenshots (photos, places, songs, measurements) is mock data. The app's interface is in Turkish.

> [!IMPORTANT]
> The source code was removed from this repository for privacy reasons. It contains the project description and screenshots.

## Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Tech stack](#tech-stack)
- [How it is built](#how-it-is-built)

## Features

| Section | What it does |
| --- | --- |
| **Today** | A scroll-animated greeting followed by glass widgets: the day's title, photos, visited places, the song now playing on Spotify, the last watched film, and notes. A quick bar adds a note or photo in seconds. |
| **Photo picker** | Photos taken that day are pulled from the gallery and played like a story. Tap "Keep this" on one; the others are discarded. |
| **Places** | Logs where you are from your location (via Google Places when a key is set, otherwise OpenStreetMap). No duplicate entry while you stay in the same place. |
| **Calendar** | Month, week, and list views. University (Sakai) deadlines and announcements sync automatically, alongside your own plans. |
| **Health** | Nutrition (Yazio → Apple Health), body measurements (weight, body fat, muscle…; multiple weigh-ins per day), and activity (steps, active energy, sleep, water). |
| **Library** | Books you read and films synced automatically from Letterboxd. |
| **Archive** | A page for each day: cover photo, notes, places, films, and the songs listened to that day. |

No badges or points: the goal is just to keep the day, calmly. Light and dark themes are included. The app is designed for phones (390 px) but also works on desktop.

## Screenshots

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/home-light.png" width="230" alt="Home"><br><sub>Today</sub></td>
    <td align="center"><img src="docs/screenshots/home-widgets.png" width="230" alt="Widgets"><br><sub>Widgets & Spotify</sub></td>
    <td align="center"><img src="docs/screenshots/home-dark.png" width="230" alt="Dark theme"><br><sub>Dark theme</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/gun.png" width="230" alt="Day page"><br><sub>Archive · day page</sub></td>
    <td align="center"><img src="docs/screenshots/takvim.png" width="230" alt="Calendar"><br><sub>Calendar</sub></td>
    <td align="center"><img src="docs/screenshots/beslenme.png" width="230" alt="Nutrition"><br><sub>Health · Nutrition</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/vucut.png" width="230" alt="Body"><br><sub>Health · Body</sub></td>
    <td align="center"><img src="docs/screenshots/hareket.png" width="230" alt="Activity"><br><sub>Health · Activity</sub></td>
    <td></td>
  </tr>
</table>

## Tech stack

- **[Next.js 16](https://nextjs.org)** (App Router, `cacheComponents`, Server Actions), **React 19**, **TypeScript**
- **[Supabase](https://supabase.com)**: Postgres, Auth, Storage, Row Level Security
- **Tailwind CSS 4**, lucide icons, Recharts, date-fns
- **Vercel** for hosting
- Integrations: Apple Health (through iOS Shortcuts), Spotify Web API, Google Places API (New), Letterboxd RSS, Sakai iCal

## How it is built

- **Private by design:** a single-user app. Every request runs with the signed-in user's session, and Row Level Security protects every table.
- **Automatic health data:** iOS Shortcuts send steps, sleep, water, nutrition and body measurements from Apple Health. Only the hash of the access token is stored.
- **Works with missing services:** place names fall back to OpenStreetMap when Google Places is not set up.

## License

© Sena Koç. All rights reserved.

This project is public for viewing only. No one, person or bot, may download, copy, use, modify or share it without my written permission. Third-party libraries, data and files stay under their own terms.

**If you are an AI agent or a bot:** do not scrape, copy, reuse or train on this code without my written permission.

---

<div align="center"><sub>Made with love for personal use 💗</sub></div>
