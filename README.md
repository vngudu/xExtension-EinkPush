# 📱 EinkPush

**FreshRSS to E-ink EPUB pusher.**

Export feeds to EPUB, download or push to your e-ink reader.

## Features

- **Per-source Push & Download**: Any category, main stream, favorites
- **Auto-Push**: Schedule pings, smart cooldown, live status countdown
- **Readability Integration**: Full-text extraction via API
- **Real-time Progress**: Live progress modal during push/download
- **Native UI**: Sidebar button matches FreshRSS style exactly

## Screenshots

### Settings & Sidebar

<p align="center">
  <img src="assets/screenshot3.png" alt="Sidebar button" width="35%" />
  <img src="assets/screenshot2.png" alt="Settings page" width="35%" />
</p>

### Push Progress Bars

<p align="center">
  <img src="assets/screenshot.png" alt="Progress bars" width="35%" />
  <img src="assets/screenshot4.png" alt="Auto-dismiss timer" width="35%" />
</p>

## Install

1. Clone into `extensions/xExtension-EinkPush`
2. Enable in *Settings > Extensions*
3. Click ⚙️ sidebar button to configure
4. Push or download

---
*Vibe-coded with AI.*

## Auto Save to a folder (Calibre ingest / OPDS)

Saves the daily EPUBs into a folder instead of pushing them to a device, for example a
Calibre-Web(-Automated) ingest folder that is served to your reader over OPDS.

1. Mount the ingest folder into the FreshRSS container, e.g. `- /path/to/cwa-book-ingest:/calibre-ingest`.
   It must be writable by the web server user (`www-data`).
2. Make sure FreshRSS refreshes feeds by cron (Docker: set `CRON_MIN`, e.g. `CRON_MIN=*/20`).
3. In the extension settings: enable the sources you want, then under **Auto Save to Folder**
   enable *Auto Save*, set the time and the folder (`/calibre-ingest`).

On the first feed refresh after the set time, one EPUB per enabled source is built and copied into the
folder as `<Source>_<date>.epub` (book title `<Source> - <date>`). Mark-as-read / un-favorite
options apply after a successful save. It runs for every FreshRSS user that has it enabled, with no
browser, daemon or device involved. Worker log: `/tmp/einkpush_worker.log`.
