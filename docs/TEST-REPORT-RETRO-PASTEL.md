# Retro Pastel UI — V2.22 visual revision

- Existing light mode redesigned; dark mode and automatic theme selection retained.
- Only index.html CSS changed. All scripts and markup outside the style block byte-identical; other original files unchanged.
- Chromium, in-memory test document with synthetic authenticated session and empty planner; external network blocked. Test-only session injection is NOT included in release.
- PASS: login gate rendered; all 14 pages rendered at 360, 768, 1024, 1440 px without document-level horizontal overflow (56 checks); no uncaught page errors during run. Dark background token unchanged.
- NOT RUN: live Supabase authentication/sync, actual persistence, IME, full keyboard interaction, offline/PWA, actual populated data, 200% zoom, exhaustive WCAG audit. Existing topbar version text V2.21 retained; README identifies original V2.22.
- Preview uses synthetic empty data; network-error toast cleared only for screenshot.
