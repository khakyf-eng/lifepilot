# LifePilot

A Persian-first, right-to-left personal life-management prototype, initially designed for members of «روشانو».

## Features
- Conditional onboarding and profile photo
- Home dashboard, daily/weekly/monthly Persian calendar, upcoming list, conflict suggestions
- «کار من در روشانو»: personal work profile, tasks, projects, meetings, events, colleagues
- AI chat that proposes calendar changes and applies them only after approval
- Voice input (browser dependent), private journal, contacts with group SMS preview, interests and activities

## Important limitation: AI chat
The chat uses the Claude Artifact runtime (`window.claude.use('sample')`). **It works only when the app is opened as a Claude Artifact.** Run anywhere else (local server, GitHub Pages), the app shows that AI is unavailable and chat cannot be sent. Everything else is meant to work. A standalone AI chat needs your own backend that calls an AI API; never put an API key in `index.html`.

## Other limitations
- No accounts or login. Data is stored in the browser's `localStorage` (key `lifepilot`), separately for each address, so data entered in the Artifact does not appear in a self-hosted copy.
- SMS is preview only; nothing is sent.
- Weekly meetings create 8 occurrences.

## Project structure
- `index.html`: the whole app (HTML, CSS, JavaScript)
- `README.md`, `.gitignore`

## Dependencies
Loaded from the internet at runtime; nothing to install:
- React 18.3.1 and ReactDOM 18.3.1 (jsDelivr)
- htm 3.1.1 (jsDelivr)
- Vazirmatn font (Google Fonts)

Environment variables: none.

## Run locally
With Python 3 installed:

    python3 -m http.server 8000

Then open http://localhost:8000

## Build and deploy
There is no build step. Upload the files to any static host.

GitHub Pages: Settings → Pages → Deploy from a branch → `main`, `/ (root)`. Pages on a private repository needs a paid GitHub plan, and the published site is normally public even when the repository is private.
