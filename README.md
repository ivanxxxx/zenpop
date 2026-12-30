# ZenPop 禪泡泡

**Tap. Pop. Breathe.** — a one-tap zen bubble game with generative pentatonic music.

🎮 **Play:** https://ivanxxxx.github.io/zenpop/ (or scan the QR / open on your phone)

## What is it?

ZenPop is a relaxing one-tap bubble popping game designed around the 2026 casual-game formula:

- **One-touch control** — tap bubbles to pop them
- **Generative music** — every pop plays a note from the C major pentatonic scale, so it's impossible to make an ugly sound. Consecutive pops climb the scale.
- **Flow state** — 12+ combo triggers FLOW mode: double score, richer harmonies, screen bloom
- **Two modes** — Zen (endless, no pressure) and Blitz (60-second score attack)
- **5 unlockable worlds** — Ocean → Sunset → Aurora → Forest → Nebula (unlocked by lifetime score)
- **Daily streaks** — build a habit, not an obligation
- **Zero friction** — no ads, no accounts, no timers in Zen mode, works fully offline (PWA, add to home screen)

## Tech

Single self-contained HTML file. No dependencies, no build step, no tracking.

- Canvas 2D rendering with devicePixelRatio support
- WebAudio synthesized audio (oscillators + filters, zero audio assets)
- PWA: manifest + service worker, offline-first cache
- localStorage for streaks, bests, unlocks (private-mode safe)
- Haptics via Vibration API on Android

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire game (self-contained) |
| `manifest.webmanifest` | PWA manifest |
| `sw.js` | Service worker (offline cache) |
| `icon-192.png` / `icon-512.png` | App icons |
| `og-image.png` | Social share image |

## License

MIT