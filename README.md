# FIFA SmartVerse AI

AI-powered Stadium Operations & Fan Experience Platform for FIFA World Cup 2026 — built with React, Tailwind CSS, Framer Motion, Chart.js, and React Router.

## Quick start

```bash
npm install
npm run dev
```

Open the printed local URL. The app runs in **demo mode** out of the box — no API keys required. Every page is fully interactive with realistic simulated data.

## Project structure

```
src/
  components/
    layout/     Navbar, Footer, FloatingAssistant
    ui/         PageHeader, StatCard, StadiumMap, StaticPage
    charts/     Chart.js registration + shared theme
  pages/        One file per route (Home, Assistant, Navigation, CrowdIntelligence, ...)
  services/     authService, geminiService, stadiumDataService (mock + real API paths)
  context/      ThemeContext, AuthContext, NotificationContext
  hooks/        useLiveTick (drives the simulated live data)
  firebase/     Firebase app initialization
  utils/        mapData (stadium POI layout)
```

## Connecting real services

The app is wired so each integration is a drop-in swap — nothing needs to be rearchitected.

### Firebase (Auth + Firestore)
1. Create a project at https://console.firebase.google.com
2. Enable Email/Password Authentication and Firestore
3. Copy `.env.example` to `.env` and fill in the `VITE_FIREBASE_*` values
4. The app automatically switches from demo auth to real Firebase auth once a key is present (`src/services/authService.js`)

### Gemini API (AI Stadium Assistant + Multilingual Assistant)
1. Get a key at https://aistudio.google.com/apikey
2. Add `VITE_GEMINI_API_KEY` to `.env`
3. **Important:** for a production deployment, proxy Gemini calls through your own backend rather than shipping the key in the frontend bundle. `src/services/geminiService.js` calls the API directly, which is fine for a demo/hackathon build but should not ship to production as-is.

### Google Maps (Smart Navigation)
The Smart Navigation page currently ships with `StadiumMap.jsx`, a stylized SVG map with the same POI/search/routing UX as a real map, so the feature works without any key. To go live:
1. Add `VITE_GOOGLE_MAPS_API_KEY` to `.env`
2. Install `@react-google-maps/api`
3. Replace the `<svg>` in `StadiumMap.jsx` with a `<GoogleMap>`, mapping the existing POIs in `src/utils/mapData.js` to real lat/lng coordinates

## Pages

Home · AI Stadium Assistant · Smart Navigation · Crowd Intelligence Dashboard · Volunteer AI Copilot · Organizer Control Center · Accessibility Hub · Transport Assistant · Sustainability Dashboard · Multilingual Assistant · Emergency Response Center · Login/Signup/Profile · About/Contact/Privacy/Terms

## Notes

- All "live" numbers (crowd density, gate congestion, energy/water usage, etc.) are simulated with smooth randomized functions in `stadiumDataService.js` — swap for Firestore `onSnapshot` listeners or a WebSocket feed to go live.
- Voice input uses the browser's `SpeechRecognition` API; voice output uses `speechSynthesis`. Both are native browser APIs, no extra dependency.
- Dark/light mode, high contrast, and large text are all persisted to `localStorage`.
