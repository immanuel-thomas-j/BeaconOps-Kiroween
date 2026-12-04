# Kiroween EOC — Requirements

## Submission Context
- **Hackathon**: Kiroween 2026
- **Category**: Costume Contest + Frankenstein
- **Project**: CrisisGrid — AI-Powered Emergency Operations Center

---

## Functional Requirements

### FR-1: Kiro Workflow Integration
- **FR-1.1** A `.kiro/steering/crisisgrid.md` file documents architecture, schema, AI model chain, design tokens, and verification steps.
- **FR-1.2** Specs directory at `.kiro/specs/kiroween-eoc/` contains `requirements.md`, `design.md`, and `tasks.md`.
- **FR-1.3** A `.kiro/hooks/` hook runs `npm run build` automatically when source files change.
- **FR-1.4** `.kiro/` is tracked by git (not in `.gitignore`).

### FR-2: Open Source Hygiene
- **FR-2.1** `LICENSE` (MIT) exists at repository root so GitHub detects it.
- **FR-2.2** `.gitignore` ignores `env/.env` and `.env` while tracking `.kiro/`.

### FR-3: Costume Contest UI Theme (Haunted/Tactical)
- **FR-3.1** CRT scanline overlay effect applied to key UI panels.
- **FR-3.2** Dark haunted-grid background with eerie green phosphor aesthetic on the landing page and dashboard.
- **FR-3.3** Animated radar sweep on the LiveMap panel in the dashboard.
- **FR-3.4** Spooky/haunted incident presets in the SMS simulator (Halloween scenarios).
- **FR-3.5** Atmospheric alert audio preserved (880Hz dual-beep on L1 incidents).
- **FR-3.6** All existing functionality remains intact and readable.
- **FR-3.7** No accessibility regressions (contrast ratios maintained).

### FR-4: Frankenstein Chimera Architecture
- **FR-4.1** Voice dispatch via Web Speech API (`Live Radio` button on TriagePage).
- **FR-4.2** Groq AI triage with 3-model fallback chain.
- **FR-4.3** Leaflet geospatial tracking on the live grid map.
- **FR-4.4** Supabase Realtime `postgres_changes` subscriptions active on Dashboard and Resources pages.
- **FR-4.5** PWA offline shell via `public/sw.js` and `public/manifest.webmanifest`.
- **FR-4.6** Resource fleet coordination (assign/release/status) via Supabase `resources` table.
- **FR-4.7** Chimera architecture visually called out in the UI (e.g., "Under the Hood" ticker on landing page; tech-stack badges).

### FR-5: Demo & Verification
- **FR-5.1** `Try Live Demo` button on landing page works without any credentials.
- **FR-5.2** `Demo Operator Login` grants full app access in demo mode.
- **FR-5.3** Zero unhandled console errors in demo mode.
- **FR-5.4** `npm run build` completes without errors.
- **FR-5.5** `README.md` documents Kiro specs, steering, and hooks usage.

---

## Non-Functional Requirements

- **NFR-1**: Build output must be under 5 MB total (excluding source maps).
- **NFR-2**: Landing page LCP < 3 s on a 4G connection.
- **NFR-3**: All pages render correctly at 375px mobile width.
- **NFR-4**: Groq API unavailability must degrade gracefully (no crash, user-visible error message).
- **NFR-5**: Supabase unavailability on Resources page falls back to local demo store.
