# FIAT LVX Financial Academy — v0.2.2

A React + Vite educational prototype featuring eight foundational course outlines, a candle-recognition assessment, a bull/bear market-decision assessment, original SVG diagrams, scoring, and review explanations.

## Deploy to GitHub Pages

1. Extract this ZIP.
2. Replace the files in the root of your academy repository with these files. Make sure the `.github/workflows/deploy.yml` file is included; GitHub hides the `.github` folder in some file pickers, so upload it using Git or GitHub's web editor if needed.
3. Commit the changes to the `main` branch.
4. In the repository, open **Settings → Pages**. Under **Build and deployment**, select **GitHub Actions** as the source.
5. Open **Actions** and wait for **Deploy FIAT LVX Financial Academy to GitHub Pages** to finish successfully.
6. Open the Pages URL shown in **Settings → Pages** and hard-refresh the browser (Ctrl+Shift+R).

The included workflow builds the site into `dist` and publishes that folder. The Vite configuration uses relative asset paths so the app can run at either a project Pages URL or a user/organization Pages URL.

## Run locally

Requires Node.js 20 or newer.

```bash
npm install
npm run dev
```

To create a production build:

```bash
npm run build
npm run preview
```

## Current scope

This is a front-end prototype. It does not yet include user accounts, payments, protected membership access, saved progress, or a database. The chart examples are schematic educational illustrations, not live market data. Educational content only; trading involves substantial risk.
