# Session 10 — 57357 Hospital landing page (Flexbox)

Session 10: build the 57357 Hospital landing page with Flexbox.

## What the page does

A landing page for 57357 Hospital: a top bar and navigation, a hero banner with the "A Better Life For A Better Future" message, a services section with illustrated cards, and supporting sections built entirely on Flexbox so the rows wrap cleanly at smaller widths.

## Screenshot

![Session 10 page](screenshot.jpg)

## Tech used

HTML5, CSS3 (Flexbox), local image assets.

## How to open it

Open `index.html` in any modern browser. Nothing to install and no build step.
The Bootstrap stylesheets and scripts are kept inside the repository, so the page also works offline.
Some sessions need an HTTP server instead of a double click (the Bootstrap JavaScript is an ES module, which browsers block on `file://`); in that case run `python3 -m http.server` in the folder and open `http://localhost:8000`.

## File structure

```
index.html — page markup
css/style.css — all styling
img/ — photographs and icons used on the page
NOTES.pdf — written notes for the session
OUTPUT.pdf — rendered output
```

## Notes

Written as part of the Creativa Front-End course, Bootstrap track.
