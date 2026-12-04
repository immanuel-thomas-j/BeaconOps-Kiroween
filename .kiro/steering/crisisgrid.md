# CrisisGrid — Kiro Steering Document

## Project Identity
- **Name**: CrisisGrid
- **Category**: Kiroween 2026 Hackathon — Costume Contest / Frankenstein
- **Description**: AI-powered Emergency Operations Center (EOC) that turns unstructured distress calls into structured, mapped rescue missions in real time.

---

## Architecture Overview

```
src/
├── App.jsx                    — React Router v6 routes, AuthContext provider
├── main.jsx                   — Vite entrypoint, StrictMode
├── index.css                  — Tailwind base + custom CSS (glassmorphism, tickers, CRT overlays)
├── pages/
│   ├── LandingPage.jsx        — Public hero, live stats ticker, auth entry
│   ├── DashboardPage.jsx      — Kanban EOC board, KPI cards, LiveMap, SitRep
│   ├── TriagePage.jsx         — Groq AI triage engine, SMS sim, voice dispatch
│   ├── ResourcesPage.jsx      — Fleet management (CRUD), assign/release resources
│   └── AnalyticsPage.jsx      — Chart.js: timeline, severity, pipeline status
├── components/
│   ├── LiveMap.jsx            — Leaflet map, pulsing incident markers
│   ├── Sidebar.jsx            — Desktop nav sidebar
│   ├── MobileNav.jsx          — Mobile bottom nav
│   ├── TicketCard.jsx         — Kanban ticket card with status controls
│   ├── TicketModal.jsx        — Ticket detail modal + resource assignment
│   ├── SitRepModal.jsx        — AI SitRep display modal
│   ├── AuthModal.jsx          — Login / Demo login modal
│   └── ProtectedRoute.jsx     — Auth guard wrapper
├── context/
│   └── AuthContext.jsx        — Supabase Auth state, loginAsDemo, logOut
├── hooks/
│   └── useSpeechToText.js     — Web Speech API hook (live radio)
└── utils/
    ├── supabaseClient.js      — Supabase client init
    ├── groqChat.js            — Groq API caller with model fallback chain
    ├── getGroqKey.js          — Env-based API key retrieval
    └── resourceService.js     — Resource CRUD + local fallback store
```

---

## Supabase Schema

### `public.tickets`
| Column | Type | Notes |
|---|---|---|
| `id` | uuid | PK, default gen_random_uuid() |
| `created_at` | timestamptz | default now() |
| `time_string` | text | ISO string from client |
| `title` | text | AI-generated short title |
| `location` | text | Human-readable location |
| `landmark` | text | Nearby landmark |
| `subjects` | text | Who is affected |
| `notes` | text | Situation notes |
| `threat` | text | Threat type (Fire, Flood, etc.) |
| `asset` | text | Recommended response unit |
| `level` | text | '1' (Critical) / '2' (Elevated) / '3' (Standard) |
| `status` | text | 'pending' / 'en_route' / 'on_scene' / 'resolved' |
| `lat` | double precision | Incident latitude |
| `lng` | double precision | Incident longitude |

RLS: anon read enabled; authenticated insert/update/delete.

### `public.resources`
| Column | Type | Notes |
|---|---|---|
| `id` | uuid | PK |
| `created_at` | timestamptz | |
| `name` | text | Unit name |
| `type` | text | Ambulance / Fire Engine / Police Unit / Rescue Team / Medical Supplies |
| `callsign` | text | Radio callsign |
| `station` | text | Base station |
| `capacity` | text | Crew/gear description |
| `status` | text | 'available' / 'deployed' / 'unavailable' |
| `assigned_ticket_id` | uuid | FK → tickets(id) ON DELETE SET NULL |

---

## Groq AI — Model Fallback Chain

File: `src/utils/groqChat.js`

```
allam-2-7b  →  openai/gpt-oss-20b  →  qwen/qwen3.8-27b
```

- Tries each model in order; continues on HTTP error or empty response.
- Used in: `TriagePage` (JSON triage), `DashboardPage` (plain-text SitRep).
- API key sourced from `VITE_GROQ_API_KEY` environment variable via `getGroqKey.js`.

---

## Tailwind Design Tokens

```js
// tailwind.config.js
colors: {
  primary: '#A3E635',   // lime-400 — CTA, success, active
  alert:   '#EF4444',   // red-500  — L1 critical
}
fontFamily: {
  sans:    ['Inter', 'sans-serif'],
  mono:    ['JetBrains Mono', 'monospace'],
  display: ['Outfit', 'sans-serif'],
}
```

Landing page background: `#070C14` (deep navy).
Dashboard/inner pages: `#F6F7F5` (off-white), cards `#FFFFFF`.
EOC accent dark: `#0F1C23`.

### Kiroween Enhancements (Costume Contest Theme)
- CRT scanline overlay (`@keyframes scanlines`) applied on `.crt-overlay` elements.
- Haunted grid background uses `rgba(163,230,53,0.015)` lines for eerie green pulse.
- Animated radar sweep (`@keyframes radar-sweep`) on `DashboardPage` map panel.
- Spooky incident preset injected via `TriagePage` SMS simulator (haunted-house scenarios).
- Alert audio uses `AudioContext` square-wave beeps (880Hz double-pulse for L1).
- All accessibility preserved: readable contrast, no motion without user interaction.

---

## Kiroween Frankenstein Chimera Stack

| Capability | Technology |
|---|---|
| AI Triage + SitRep | Groq API (3-model fallback) |
| Voice Dispatch | Web Speech API (`useSpeechToText`) |
| Geospatial Mapping | Leaflet.js + OpenStreetMap |
| Real-time Sync | Supabase Realtime (`postgres_changes`) |
| Offline Shell | PWA Service Worker (`public/sw.js`) |
| Fleet Coordination | Supabase `resources` table + resourceService |
| Auth | Supabase OAuth (Google) + Demo operator mode |
| Analytics | Chart.js (line, bar, doughnut) |

---

## Verification Steps

1. `npm install` — installs all deps.
2. `npm run dev` — dev server at `http://localhost:5173`.
3. Click **Try Live Demo** — logs in as demo operator, no credentials needed.
4. On `/triage` — click **Simulate SMS** → AI triage runs → **Plot to Live Map Grid**.
5. On `/dashboard` — verify new ticket appears in Pending column and on map.
6. Click **SitRep** — Groq generates tactical briefing.
7. On `/resources` — assign a unit to an active incident; verify status changes.
8. `npm run build` — production build to `dist/`.
9. `npm run preview` — verify built app at `http://localhost:4173`.
10. Zero console errors expected (Groq key missing = graceful degradation, not crash).
