# Photo Scanner

Interactive prototype for **AntzVisitorApp** — a zoo visitor companion that lets guests capture Polaroid-style photos at each animal zone, assemble them into a playful album with a location map, and end the day with a cinematic montage ("The Ode").

## What this is

A single-file HTML prototype built with:
- **React 18** (via esm.sh)
- **Framer Motion 11** for all animations
- **htm** for React templating
- **Inter** + **Fraunces** (stand-in for New Spirit) from Google Fonts

No build step — the entire prototype is a single `index.html` file that loads everything via ESM CDN.

## Features

- **Capture ritual** — tap shutter, polaroid ejects from slot, tap to develop, save/share popup
- **Frame picker** — 6 animal-themed polaroid frames (Classic, Savanna, Arctic, Jungle, Vintage, No Frame)
- **Album with stacks** — playful 2-column grid of photo stacks grouped by zone
- **Clean street-map** — circular photo pins showing where each photo was taken
- **Stack detail** — zoomed map + zone-specific photo grid
- **Photo detail** — single photo view with frame on/off toggle, save, and share
- **Montage selection** — multi-select grid with spring-physics selection states
- **The Ode** — cinematic closing ceremony with auto-playing montage

## Design system

- Cream canvas (`#F4EEDF`) + forest green primary (`#1E3A2B`) + warm amber accent (`#C89B4C`)
- New Spirit / Fraunces for display headlines
- Inter for body and UI
- Ceremonial polaroid camera surface in warm sand (`#C8B89A`)

## Running locally

Open `index.html` in any modern browser. No build, no server required.

```sh
open index.html
```

## Deployment

Static site — deploys directly to Vercel, Netlify, GitHub Pages, or any static host.
