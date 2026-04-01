# Soundless Beatbox

A playful rhythm composer where users build silent beat patterns on a grid (kick/snare/hat/clap) and watch them come alive as animated pulses, bouncing shapes, and intensity bars—no audio required. Include a pattern library (save/load to localStorage), tempo control, swing toggle, and a “remix” button that generates a variation while preserving the groove. The app is split into clear components: step-sequencer grid, transport controls, visualizer canvas, and pattern manager with shadcn/ui dialogs.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
