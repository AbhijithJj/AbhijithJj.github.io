# Abhijith JJ — Passport Stamps & Stories

A personal travel blog documenting trips across Ireland, the UK, Italy, Germany, the Netherlands, Turkey, Morocco, Vatican City, France, and India — stories, photos, and the odd *Into the Wild* reference.

**Live site:** [abhijithjj.github.io](https://abhijithjj.github.io/)

## What's in here

This is a static site, no build step, no framework. Each destination gets its own page, and larger trips are broken down further by region/city:

- `index.html` — home page, hero section, featured stories, and the full destination list.
- `<destination>.html` — a landing page for a country (e.g. `morocco.html`, `germany.html`, `turkey.html`).
- `<destination>-story.html` / `<destination>-journey.html` — longer narrative write-ups for some trips.
- `<destination>-gallery.js` — the list of photo filenames rendered into that destination's photo grid.
- Ireland is split into individual region pages (`dublin.html`, `cork.html`, `galway.html`, `kerry.html`, `kildare.html`, `mayo.html`, `sligo.html`, `westmeath.html`, `wicklow.html`, `aran-islands.html`), each following the same page + gallery-script pattern.
- `styles.css` — shared styling for every page.
- `images/` — all photos referenced by the galleries.
- `robots.txt`, `sitemap.xml`, `.nojekyll` — SEO/GitHub Pages config.

### Adding a new destination

1. Drop the photos into `images/`.
2. Create `<destination>-gallery.js` exporting a `window.<destination>GalleryImages` array of filenames.
3. Copy an existing destination page (e.g. `morocco.html`) as a template for `<destination>.html`, update the copy and the `<script>` tag to point at the new gallery file.
4. Link the new page from a story card and/or destination pill in `index.html`.

## Running it locally

It's plain static HTML/CSS/JS, so any static file server works, for example:

```bash
npx serve .
# or
python -m http.server 8080
```

### Or with Docker

```bash
docker compose up -d --build
```
Then open http://localhost:8080

Or run the published image directly:

```bash
docker run -d -p 8080:80 abhijithjj/mywebsite:latest
```

## Deployment

The site is deployed via **GitHub Pages** from this repo (`.nojekyll` disables Jekyll processing so the static files are served as-is). The `Dockerfile`/`docker-compose.yml` are purely for running a local copy in a container — they aren't part of the deployment path.
