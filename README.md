# Physiofit Tracker

A home physiotherapy companion that keeps a recovery routine going between clinic visits. You get short guided sessions, an easy way to say "too hard", and a weekly summary your physio can read in a minute.

This repository holds the **marketing website** and the **"Try it online" web app** for the Physiofit Tracker UI/UX case study.

| Page | What it is |
|---|---|
| `index.html` | Landing page: features, how it helps, accessibility, download instructions (iPhone & Android), FAQ |
| `app.html` | The full app, playable in the browser. Sign in with any email (demo only, nothing is sent or stored) and go through setup, a guided session, rest timer, effort check, progress, weekly physio summary, symptom log and settings. Runs full-screen on phones. |

## Run it

It is a static site with no build step.

- **Locally:** serve the folder with any static server, e.g. `npx serve .`, then open `http://localhost:3000`.
- **GitHub Pages:** go to *Settings → Pages → Deploy from a branch → `main` / root*.

The pages use the lightweight `.dc` runtime in `support.js`, which loads React 18 from unpkg.

## Credits

- Design: Kanchan, UI & UX Designer, 2026
- Photos: [Unsplash](https://unsplash.com) contributors, used under the Unsplash License (incl. Vitaly Gariev, Kari Shea, Annie Spratt, Dane Wetton, FitNish Media and others)
- Typeface: Manrope (Google Fonts)

> Physiofit Tracker is a conceptual wellness project. It is not a medical device and is not intended to diagnose, treat, cure or prevent any condition.
