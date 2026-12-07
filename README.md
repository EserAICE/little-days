# Little Days · Parenting Diary

The English edition of a parenting diary for one to five children: a few lines and some photos every day.
Address: https://eseraice.github.io/little-days/ (Korean edition: https://eseraice.github.io/yuljae/)

The first time you open it, choose how many children you have (1–5) and enter their names and birthdays. They are stored **only on your phone**; the code contains no information about any child.

## What it does
- **Today**: a card for each child, plus one for them together when there are two or more. Each card shows a writing prompt (tap ↻ for another) and saves what you write automatically.
- **Photos & videos** / **Google Photos**: add several at once, give them a title and tell the story behind them, with photo prompts to get you started.
- Birthdays and every 100th day are marked, and "On this day" shows photos from past years.
- **Album** (by month; filter by child, together, or videos), **Stories** (read and search everything), **Settings** (Google Photos, backup & restore, install).

- Prompts follow each child's age (baby prompts under 18 months). Change the children any time in Settings → Our children.

## Where your diary lives
Everything you write, every photo and video, stays on your phone (browser storage). Only the app code is on GitHub.
Use Settings → **Make a backup** now and then, and keep the ZIP in Google Drive.
Backups from the Korean edition can be restored here too.

## Google Photos (one-time setup)
1. In https://console.cloud.google.com create a project.
2. APIs & Services → Library → **Google Photos Picker API** → Enable.
3. OAuth consent screen → External → add your Google address as a **test user**.
4. Credentials → OAuth client ID → **Web application**; Authorized JavaScript origins: `https://eseraice.github.io`
5. Paste the client ID into Settings → Google Photos.

The app only uses the Google Photos **Picker**: only the items you choose are copied to your phone.

## Install
- Android: open the address in Chrome → menu → Install app.
- iPhone: open in Safari → Share → Add to Home Screen.

## After changing the app
Bump `VERSION` in `sw.js` so installed copies pick up the new version.
