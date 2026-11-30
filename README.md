# Beyond Earth

Interactive 3D orbital mission application portal built with React 19, TypeScript, Vite, Three.js, and Tailwind CSS.

## Features

- **Candidate Portal (`components/LoginPortal.tsx`):** Two-tab sign-in and application flow issuing deterministic `BE-XXXXXX` manifest references, `.ics` launch-window invites, and downloadable text summaries stored in `localStorage`.
- **3D Orbital & Voxel Scenes (`components/OrbitalScene.tsx`, `components/EndermanAvatar.tsx`, `components/EnderDragonFlight.tsx`):** Interactive Three.js orbital visualization, animated voxel companion rig, and starfield background.
- **ORION Assistant (`components/Orion.tsx`, `lib/orion-ai.ts`):** Client-side mission Q&A with Wikipedia lookup, Web Speech voice synthesis, and multilingual translation.
- **NASA Imagery Gallery (`components/Gallery.tsx`, `scripts/fetch-assets.mjs`):** Curated NASA imagery with catalogue attribution in [ASSET-CREDITS.md](ASSET-CREDITS.md).

## Running Locally

Requires Node.js 22.13+ or 24+.

```bash
npm install
npm run dev
```

Open `http://127.0.0.1:5173`.

## Production Build

```bash
npm run build
npm run preview
```

To refresh NASA imagery assets:

```bash
node scripts/fetch-assets.mjs
```
