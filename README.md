# nook: find your part of London

A static website that helps renters and buyers choose where to live in London. Every borough is scored on rent or house prices, commute time to Bank, crime, air quality, parks, schools and council tax, using weights the visitor sets. Each borough has its own page with its top resident complaints, crime breakdown, flood-risk notes and postcode-level crime.

## Files

- `index.html`: the whole site (home, map explorer, borough pages, compare, about). Borough figures are in the `D` object near the top of the script.
- `boroughs.json`: borough boundaries (GeoJSON).
- `areas.json`: researched complaints and police-recorded crime per borough.
- `postcodes.json`: postcode district boundaries with one month of street-level crime.

## Hosting

It's plain static files with no build step. Any static host works (GitHub Pages, Netlify, Cloudflare Pages). For GitHub Pages: Settings → Pages → deploy from branch `main`, folder `/`. Note that Pages on a private repo needs a paid GitHub plan; otherwise make the repo public first.

To preview locally: `python3 -m http.server` in this folder, then open http://localhost:8000.

## Data sources

All sources and dates are listed on the site's "About the data" page (December 2026).

## Android app

The `app/` folder holds nook for Android, a Capacitor app that opens this site with bottom navigation. GitHub Actions builds the APK and publishes it under Releases. See `app/README.md`.
