# Harbour Rush Enhanced

A standalone enhanced build of **Harbour Rush** — a Hong Kong night-street driving game (Three.js / WebGL 2).

This repository is a **separate copy** from [`chau9ho99/harbour-rush`](https://github.com/chau9ho99/harbour-rush) and does not modify the original project.

## Play

Open in Safari on iPhone or any modern desktop browser:

**https://chau9ho99.github.io/harbour-rush-enhanced/**

The game is fully self-contained: no CDN or external requests — everything (3D scene, textures, audio) is served from this repository.

## What's enhanced in this build

- **Bloom lighting & wet-road look** — HDR bloom on neon signs, lamps and headlights, plus wet asphalt reflections.
- **Dynamic headlights & taillights** — projected beams and glowing taillight halos.
- **Drift sparks** — tyre particles when sliding around corners.
- **HK Night FM 98.7** — an original lo-fi Cantonese-style synth radio loop, plus engine, drift, crash, minibus ding, station chime and station ident audio.
- **Bilingual announcements** — Chinese / English station and road announcements (e.g. 旺角・彌敦道 / Mong Kok · Nathan Road).
- **Boot guard banner** — a safe-mode fallback notice if a device fails to initialise WebGL 2.

Portrait mobile layout (no rotate lock), touch controls, Free Roam mode, and an FX quality toggle (Auto / High / Eco) are included.

## Files

- `index.html` — the entire game (self-contained).
- `assets/` — WebP street textures and atlases.
- `audio/` — MP3 music and sound effects.
