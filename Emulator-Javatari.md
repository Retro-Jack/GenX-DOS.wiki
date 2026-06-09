# Javatari.js — Atari 2600

Javatari.js (Paulo Peccin) is the Atari 2600 bundle. The integration was one of the simplest in the suite — Javatari ships as a self-contained drop-in JS bundle with a documented config API, so the only real work was making it lay out at 4:3 inside a bezel.

## Where we started

[Javatari.js](https://github.com/ppeccin/javatari.js) is AGPL-3.0, written by Paulo Peccin (same author as WebMSX). One JS file, ~1.5 MB, no build step. Config is via a `Javatari.Configurations` object set before the library reads it. Cartridge URL goes into `cartridgeURL`.

## The launch flow

`play.html` reads `?game=<key>` from the URL, looks the entry up in `games.json` to set the document title, then configures Javatari:

```js
Javatari.Configurations = {
  cartridgeURL: game.rom,
  STATE_ROM_CART_LABEL_DEFAULT: false,
  SCREEN_RESIZE_DISABLED: true
};
```

Then injects `javatari.js`. The library initialises the `#javatari-screen` div with its own canvas, loads the cart, autoboots.

## The layout

The 2600 has a native NTSC resolution of 160×192 (160 visible across, 8:7 pixel aspect ratio displayed at 4:3 by convention). Javatari handles the upscaling internally; we just need the container to be 4:3 and the canvas to fill it. CSS:

```css
#javatari-screen {
  box-shadow: 2px 2px 10px rgba(0, 0, 0, .7);
}
```

The shadow is for the (current) frameless-canvas era; once bezels land the shadow will come off in favour of the bezel frame.

## Per-game configuration

Each entry in `games.json` is a `{title, rom}` record. The `rom` field points at a file under `roms/`. Javatari handles `.bin` cart files directly — no header twiddling, no bank-format guessing.

## Bundle layout

```
emulators/javatari/
├── play.html            ← thin config + load wrapper
├── javatari.js          ← upstream, ~1.5 MB
├── LICENSE              ← AGPL-3.0
├── controls.html
├── games.json
└── roms/
    └── *.bin            ← 2600 cart images
```

## Related

- [[Emulator-WebMSX]] — same author, sibling emulator
- [[Emulator-JS7800]] — sibling Atari machine
- [[Emulators]] — index
