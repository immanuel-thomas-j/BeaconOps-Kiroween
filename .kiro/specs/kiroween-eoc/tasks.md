# Kiroween EOC — Task List

## Status Legend
- ✅ Done
- 🔄 In Progress
- ⬜ Pending

---

## Phase 1: Kiro Infrastructure

| # | Task | File(s) | Status |
|---|---|---|---|
| 1.1 | Create `.kiro/steering/crisisgrid.md` | `.kiro/steering/crisisgrid.md` | ✅ |
| 1.2 | Create spec requirements | `.kiro/specs/kiroween-eoc/requirements.md` | ✅ |
| 1.3 | Create spec design doc | `.kiro/specs/kiroween-eoc/design.md` | ✅ |
| 1.4 | Create spec task list | `.kiro/specs/kiroween-eoc/tasks.md` | ✅ |
| 1.5 | Create build hook | `.kiro/hooks/on-source-change.json` | ✅ |

## Phase 2: Repository Hygiene

| # | Task | File(s) | Status |
|---|---|---|---|
| 2.1 | Add MIT LICENSE | `LICENSE` | ✅ |
| 2.2 | Verify `.gitignore` tracks `.kiro/` | `.gitignore` | ✅ |
| 2.3 | Verify `env/.env` is ignored | `.gitignore` | ✅ |

## Phase 3: Kiroween UI — Costume Contest Theme

| # | Task | File(s) | Status |
|---|---|---|---|
| 3.1 | Add CRT scanline, radar sweep, ghost flicker CSS | `src/index.css` | ✅ |
| 3.2 | Haunted-grid + CRT overlay on hero, Kiroween tech ticker | `src/pages/LandingPage.jsx` | ✅ |
| 3.3 | Radar sweep on map panel, chimera badge, dark toasts | `src/pages/DashboardPage.jsx` | ✅ |
| 3.4 | CRT overlay on triage input, Halloween SMS presets | `src/pages/TriagePage.jsx` | ✅ |
| 3.5 | Scanline accent, animated utilization glow | `src/pages/ResourcesPage.jsx` | ✅ |
| 3.6 | Green-accented Chart.js themes | `src/pages/AnalyticsPage.jsx` | ✅ |

## Phase 4: Verification

| # | Task | Status |
|---|---|---|
| 4.1 | `Try Live Demo` works, zero console errors | ✅ |
| 4.2 | `npm run build` passes | ✅ |
| 4.3 | README updated with Kiro section | ✅ |

---

## Acceptance Criteria

- All 5 pages render without errors in demo mode.
- CRT/radar/ghost animations visible but not distracting.
- Groq API key missing = graceful error message, not crash.
- Build output in `dist/` with no Vite errors.
- `.kiro/` committed and visible on GitHub.
- `LICENSE` detected by GitHub as MIT.
