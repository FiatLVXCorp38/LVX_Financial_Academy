# FIAT LVX Financial Academy — v0.3.0

React + Vite educational prototype with eight foundational course outlines, candle-recognition and bull/bear market-decision assessments, original SVG diagrams, scoring, and review explanations.

## GitHub Pages deployment (important)

1. Extract this ZIP.
2. Replace the repository contents with the contents of this folder. Keep the `.github` folder and its `workflows/deploy.yml` file. It must be at exactly `.github/workflows/deploy.yml` in the repository, not at the repository root.
3. Commit and push to `main`.
4. In GitHub, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.
5. Open **Actions**. The workflow named **Deploy FIAT LVX Financial Academy** should run. Wait for both Build and Deploy jobs to complete successfully.
6. Open the Pages URL shown under **Settings → Pages**, then hard-refresh with Ctrl+Shift+R.

The workflow builds the React/Vite source into `dist` and publishes that built output. Do not publish the raw repository root as a static site; `index.html` points to JSX source that must first be compiled by Vite.

## Run locally

Requires Node.js 20 or newer.

```bash
npm install
npm run dev
```

## Current scope

This is a front-end prototype. It does not yet include user accounts, payments, protected membership access, saved progress, or a database. Chart examples are schematic educational illustrations, not live market data. Educational content only; trading involves substantial risk.


## v0.3.0 learning feedback
- Answers now trigger immediate correct/incorrect feedback.
- Each response explains the correct concept, reviews why the other choices do not fit, and provides an LVX trading takeaway.
- Candle lessons reinforce context over isolated pattern signals.
- Market-decision lessons reinforce the LVX 1H / 30M / 15M / 5M hierarchy.
