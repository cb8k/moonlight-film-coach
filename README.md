# Moonlight Film Coach — 月光放映室 Moon

Drop a photo. In 15 seconds, get a film recipe and a composition guide.
**Your photo never leaves your browser.**

Moonlight Film Coach is a single-file, zero-dependency web companion to
[Moon （月光放映室）](https://github.com/cb8k/moon-cam-demo), an offline film
camera app. It was built during Merry Shipmas Online (December 2026).

## How it works

- **Local analysis only** — the photo is analyzed entirely in your browser
  (brightness, warmth, colour). Nothing is uploaded, and no EXIF data is read.
- **Film recipe** — based on the light and color of your shot, it recommends
  a film look to try next time you shoot.
- **Composition template** — a rule-of-thirds overlay and framing guidance
  matched to your scene, so the next frame is composed before you press
  the shutter.
- **Screening card** — download a shareable card with your recipe and
  composition notes, or copy your result as text to share for feedback.
- **Recipe-look preview** — toggle a before/after grade matched to the
  recommended recipe, right on your photo. Drag and drop works too.

## Run it

Open `index.html` in any modern browser — no build step, no server, no
account. Or use the hosted version:
**https://cb8k.github.io/moonlight-film-coach/**

Feedback: [open an issue](https://github.com/cb8k/moonlight-film-coach/issues/new?title=Recipe%20feedback%3A%20)
with the scene you dropped in and the recipe you expected.

## Iteration log

- **v1 (2026-12-14)** — first public build: local photo analysis, film
  recipe + composition template, downloadable screening card, English UI.
- **v2 (2026-12-15)** — drag-and-drop photo loading, recipe-look
  before/after preview, one-tap copy of your result for feedback.
  Prepared while deployment waits for a browser slot; still zero-login,
  zero-upload, single file.
- **v3 (2026-12-16)** — first live QA pass after GitHub Pages went up:
  copied results now carry the live link, the page links to a real
  feedback form (GitHub Issues), unreadable files (e.g. HEIC) explain
  themselves instead of failing silently, the screening card wraps its
  composition text instead of truncating it and keeps the previewed
  recipe look, and share metadata was added.
