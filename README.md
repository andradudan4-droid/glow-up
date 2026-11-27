# Glow Up

A personal habit tracker for daily routines: water, steps, workouts, time
outside and progress over time. It's built as an installable web app (PWA).

**Live:** [andradudan4-droid.github.io/glow-up](https://andradudan4-droid.github.io/glow-up/)

## Features

- Daily check-ins for water, steps, workouts and time outside
- Progress view over the past days and weeks
- Installs to the phone home screen and works offline (service worker +
  web app manifest)
- All data stays on the device (`localStorage`); there's no account and no
  server.

## Structure

```
glow-up-app/
  index.html               the whole app (HTML, CSS, JS)
  manifest.webmanifest     install metadata
  sw.js                    service worker for offline use
```

## Run locally

```bash
cd glow-up-app && python3 -m http.server 8000
```

Hosted on GitHub Pages.
