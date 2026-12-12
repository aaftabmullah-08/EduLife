# EduLife

**One study app for a student's whole day.** EduLife puts the tools a student needs in a single, private, offline-first app, instead of five separate apps.

> Status: working prototype (single HTML file). Open `EduLife.html` in Chrome, Edge, Firefox or Safari.

## The idea

Students switch between a calculator, a notes app, a timer, a planner and a music app while studying. EduLife brings them together, keeps everything on the student's own device, and protects it with encryption.

## Features

| Feature | What it does |
|---|---|
| **Login and sign up** | Unique username and strong password. Password reset with a recovery code. |
| **Calculator** | Scientific functions (sin, cos, tan, log, ln, square root, powers, factorial), degrees or radians, history. |
| **Study materials** | Save images, videos, PDFs and text notes from the gallery. Tag by subject, search, filter, open PDFs in the app, share files. |
| **Timer** | Focus countdown with presets and chime, plus a stopwatch with laps. Focused minutes are counted per day. |
| **Timetable** | Plan the day, repeat tasks daily or on weekdays, tick off tasks, see progress, edit anytime. |
| **Relax** | Playlist of downloaded songs (shuffle, repeat) and saved Spotify playlists that play inside the app. |
| **Reminders** | Pop-up and optional phone notification before each task. |
| **Backup and restore** | One encrypted file to keep a safe copy or move to a new device. |
| **Security settings** | Change password, new recovery code, auto-lock after inactivity, delete account. |
| **User guide** | Built-in instructions for every feature. |

## Privacy and security

- All notes, files, tasks and songs are encrypted with AES-256-GCM in the browser before they are stored.
- The encryption key is protected by the user's password (PBKDF2, 310,000 rounds). The password is never stored.
- Nothing is sent to a server. There are no ads and no tracking.
- Works fully offline once opened.

## How to run

1. Download `EduLife.html`.
2. Open it in a normal web browser (not a document viewer such as Mi Viewer or WPS).
3. Optional: in Chrome on Android, tap the menu and choose **Add to Home screen**.

## Known limits of the prototype

- Data lives in one browser on one device. Use Backup and restore to move it.
- Reminders only work while the app is open.
- The login protects data on the device. It is not an online account.
- Spotify playback needs internet, and full songs need Spotify Premium.

## Roadmap

1. Weekly timetable grid and exam countdowns
2. Flashcards and study statistics
3. Attendance and marks tracker
4. Real Pomodoro cycle (focus and break)
5. Optional accounts with cloud sync and background reminders (needs a small server)
6. Installable Android and iOS apps

## Built with

Plain HTML, CSS and JavaScript. Web Crypto for encryption, IndexedDB for storage, pdf.js for PDF viewing. No frameworks and no server.

## License

Choose a license when you decide how to share it (for example MIT).
