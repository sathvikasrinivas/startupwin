# Sathvika Startup Win

A browser-based startup evaluation MVP with revenue scenarios, an illustrative valuation range, performance scoring, recommendations, detailed methodology, and printable reports.

## Run locally

Open `index.html` in a browser. The app has no build step or package dependencies. Reports are saved in that browser's local storage and are not synced between devices.

## Project files

- `index.html` contains the page structure and content.
- `styles.css` contains the responsive visual design and print styles.
- `app.js` contains form handling, calculations, dashboard rendering, and local report storage.

## GitHub Pages

The workflow in `.github/workflows/pages.yml` deploys the site from the repository root when changes are pushed to `main`. In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions** if it is not already selected.

## Estimate limitations

Forecasts compound the user-provided monthly growth rate into conservative, base, and optimistic scenarios. The valuation is a simplified revenue-multiple estimate adjusted by the selected business model, stage, growth, retention, and margin. The app does not connect to a trained prediction model, external industry benchmarks, a backend, authentication, or encrypted server storage. Estimates are not guarantees, investment advice, or formal financial valuations. Do not enter sensitive information into this browser-only MVP.