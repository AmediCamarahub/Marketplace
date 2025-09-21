# Bayely (PWA-ready)

This is the Bayely starter marketplace project — a Next.js app with PWA support, translations, listings, and a debug analytics dashboard.

## Quick start

```bash
unzip bayely-pwa.zip
cd bayely_project
npm ci
npm run dev
```

- Dev server: http://localhost:3000
- Debug logs: http://localhost:3000/debug-logs

## Notes
- Icons and screenshots are included under `public/icons` and `public/screenshots`.
- The project uses localStorage for listings and event logs (no backend).
- PWA manifest is at `public/manifest.json`.
- To enable full service worker generation with `next-pwa`, install the dependency and configure it in `next.config.js` (we included a safe example you can enable).

If you need, I can provide a one-command script to build a production-ready bundle and verify PWA generation.
