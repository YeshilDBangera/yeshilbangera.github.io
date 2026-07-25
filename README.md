# Yeshil Bangera — Portfolio

Personal portfolio website for [Yeshil Bangera](https://yeshilbangera.github.io), a Senior Data Analyst focused on analytics engineering, business intelligence, and production automation.

## What is included

- Responsive dark-tech visual design
- Accessible keyboard and mobile navigation
- Professional expertise and selected work
- Public GitHub project highlights
- Search and social metadata
- Custom 404 page, robots file, and sitemap
- Lightweight static deployment with no runtime dependencies

## Run locally

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Deployment

Changes merged into `main` are packaged by `.github/workflows/deploy.yml` and published to the `gh-pages` branch for GitHub Pages.

## Core files

- `index.html` — site content and structure
- `assets/css/portfolio.css` — design system and responsive layout
- `assets/js/portfolio.js` — navigation and reveal interactions
- `.github/workflows/deploy.yml` — GitHub Pages deployment
