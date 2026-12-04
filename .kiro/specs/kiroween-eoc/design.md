# Kiroween EOC — Design Document

## Visual Identity: Haunted Tactical Command

CrisisGrid for Kiroween 2026 adopts a **"haunted operations center"** aesthetic — the grid has gone dark, the phosphor screens are glowing, and something is watching from the shadows. Every enhancement is cosmetic and atmospheric; the operational data model is unchanged.

---

## Color Palette (Extended for Kiroween)

| Token | Hex | Usage |
|---|---|---|
| `--bg-void` | `#070C14` | Page void / deep space |
| `--bg-panel` | `#0D1625` | Glass panels |
| `--primary` | `#A3E635` | Lime phosphor — primary CTA, active state |
| `--primary-dim` | `rgba(163,230,53,0.15)` | Soft glow, backgrounds |
| `--alert` | `#EF4444` | L1 critical red |
| `--haunted-green` | `#39FF14` | Neon ghost green (scanline / CRT accent) |
| `--radar-sweep` | `rgba(163,230,53,0.08)` | Radar cone fill |
| `--scanline` | `rgba(0,255,100,0.03)` | CRT scanline stripe |
| `--grid-line` | `rgba(255,255,255,0.03)` | Background grid |

---

## Layout & Components

### LandingPage (`LandingPage.jsx`)
- **Background**: Tech grid stays; add `haunted-grid` variant with slightly brighter green lines.
- **Hero**: Existing copy unchanged; add subtle CRT flicker animation on the hero heading.
- **"Under the Hood" ticker**: Extend with Kiroween tech items (Voice AI, Radar Grid, Phantom Uplink).
- **CTA section**: Add eerie green glow pulse to the glass panel.

### DashboardPage (`DashboardPage.jsx`)
- **Map panel**: Animated radar sweep overlay using `@keyframes radar-sweep` — a rotating green cone that completes one revolution every 4 seconds. Layered above the Leaflet map using `pointer-events: none`.
- **KPI cards**: Dark mode version of the cards (keep white bg for readability; add `border-primary/20` glow on Critical L1 card when criticalCount > 0).
- **SitRep button**: Add subtle pulse animation when criticalCount > 0.
- **Toast**: Dark toast styling — `bg-[#0D1625] border-primary/40` for the new incident toast.

### TriagePage (`TriagePage.jsx`)
- **Input panel**: Add `.crt-overlay` div on top of the textarea for scanline effect.
- **SMS presets**: Inject 3 Kiroween-flavored scenarios (haunted house, pumpkin patch, ghost town).
- **Output panel**: Add a faint green phosphor glow to the ticket result card.

### ResourcesPage (`ResourcesPage.jsx`)
- **Header**: Subtle green scanline overlay on the header panel.
- **Utilization bar**: Change to animated lime fill with glow on `>80%`.

### AnalyticsPage (`AnalyticsPage.jsx`)
- **Chart colors**: Dark chart background panels with green-accented datasets.
- **Timeline chart**: borderColor → `#A3E635`, fill → `rgba(163,230,53,0.1)`.

---

## New CSS Classes (added to `index.css`)

```css
/* CRT Scanline overlay */
.crt-overlay {
  pointer-events: none;
  position: absolute;
  inset: 0;
  background: repeating-linear-gradient(
    0deg,
    rgba(0, 255, 100, 0.03) 0px,
    rgba(0, 255, 100, 0.03) 1px,
    transparent 1px,
    transparent 4px
  );
  z-index: 10;
  border-radius: inherit;
}

/* Radar sweep animation */
@keyframes radar-sweep { ... }
.radar-sweep { ... }

/* Ghost flicker on headings */
@keyframes ghost-flicker { ... }
.ghost-flicker { ... }

/* Haunted grid (brighter variant) */
.haunted-grid { ... }

/* Phosphor glow on primary text */
.phosphor-glow { text-shadow: 0 0 8px rgba(163,230,53,0.6); }
```

---

## Chimera Architecture Diagram (UI callout)

A floating badge on the Dashboard header reads:

```
⚡ FRANKENSTEIN STACK: Voice AI · Groq Triage · Leaflet Grid · Supabase Realtime · PWA Shell
```

This is rendered as a small scrolling horizontal ticker below the main header on desktop, invisible on mobile to preserve space.

---

## Accessibility Notes

- CRT scanlines use `opacity: 0.03` — imperceptible to most users, below WCAG contrast threshold for decorative overlays.
- Radar sweep uses `pointer-events: none` — no interaction interference.
- Ghost flicker only on decorative hero elements, not on body copy.
- `prefers-reduced-motion: reduce` media query disables all animation classes.

---

## File Change Summary

| File | Change |
|---|---|
| `src/index.css` | Add: `.crt-overlay`, `@keyframes radar-sweep`, `.radar-sweep`, `@keyframes ghost-flicker`, `.ghost-flicker`, `.phosphor-glow`, `.haunted-grid` |
| `src/pages/LandingPage.jsx` | Add `haunted-grid` class, CRT overlay on hero, Kiroween tech items in ticker |
| `src/pages/DashboardPage.jsx` | Radar sweep on map panel, dark toasts, chimera stack badge |
| `src/pages/TriagePage.jsx` | CRT overlay on input panel, Kiroween SMS presets |
| `src/pages/ResourcesPage.jsx` | Scanline header accent |
| `src/pages/AnalyticsPage.jsx` | Green-accented chart colors |
| `src/components/LiveMap.jsx` | Dark tile layer option |
| `.kiro/steering/crisisgrid.md` | Created |
| `.kiro/specs/kiroween-eoc/*.md` | Created |
| `.kiro/hooks/on-source-change.json` | Created |
| `LICENSE` | MIT created |
| `README.md` | Updated with Kiro + Kiroween section |
