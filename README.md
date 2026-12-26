# Portfolio

My personal portfolio site: a single static page, no build step, served by GitHub Pages at
https://mahmoudabdallatief.github.io/portfolio/

## Files

- `index.html` - the page
- `style.css` - all styles (dark theme, responsive)
- `mahmoudhoda.jpg` - hero photo
- `assets/` - favicon, Apple touch icon, link-preview image (`og-image.png`), and the CV PDF

## Run it locally

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

## Publishing

Push to the default branch. GitHub Pages serves the repo root, so the page updates within a minute or two.
If a link preview looks stale after an update, ask WhatsApp or LinkedIn to refresh it - they cache the image.

## Editing notes

- The CV button downloads `assets/Mahmoud-Abdallateef-CV.pdf`; keep that file name or update the `href`.
- The featured project screenshot is `assets/facebook-feed.png`.
- The "Watch demo" button on the featured project needs the video link in its `href`.
