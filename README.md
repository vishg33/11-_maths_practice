# 11+ Topic Worksheet Generator

Pick a topic (e.g. **Ratio and Proportion**) and a subtopic (e.g. **Sharing an Amount in a Ratio**), choose how many questions and what difficulty, and generate a fresh, randomised worksheet every time. Download the question sheet and a separate answer key as PDFs — both print cleanly on mobile or desktop.

**Covers 9 topics / 27 subtopics** of the 11+ maths syllabus: Number, Fractions/Decimals/Percentages, Ratio and Proportion, Algebra, Geometry, Area/Perimeter/Volume, Statistics/Probability, Units/Time/Money, and Worded Problems.

No login, no server, no build step — it's a static site that runs entirely in the browser.

## Run it locally right now

Just open `index.html` in a browser. Everything works offline once loaded (PDF generation needs the jsPDF library to load once from a CDN the first time).

## Deploy to GitHub Pages (free public URL for your phone)

1. **Create a new repository** on GitHub, e.g. `11plus-worksheets` (public).
2. **Upload these files** to the repo root: `index.html`, `app.js`, `generators.js`, `manifest.json`, `sw.js`, `icon.svg`.
   - Easiest way: on the repo's GitHub page, click **Add file → Upload files**, drag all six files in, and commit.
3. Go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Under **Branch**, choose `main` and folder `/ (root)`, then **Save**.
6. Wait about a minute, then refresh the Pages settings page — it will show your live URL, something like:
   `https://<your-username>.github.io/11plus-worksheets/`
7. Open that URL on your phone.

## Install it on your phone (add to home screen)

- **iPhone (Safari):** open the URL → tap the Share icon → **Add to Home Screen**.
- **Android (Chrome):** open the URL → tap the **⋮** menu → **Add to Home screen** (or you'll see an automatic install prompt).

Once installed it opens full-screen like a normal app and works offline.

## Updating the question topics later

All question logic lives in `generators.js` in one place — `TOPIC_TREE` at the bottom lists every topic and subtopic, each pointing at a small generator function above it. To add a new subtopic, write a function that returns `{ q: "...", a: "..." }` and add it to the relevant topic's `subtopics` array. No other file needs to change.
