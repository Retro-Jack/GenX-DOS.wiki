# JS7800 — Atari 7800

JS7800 (raz0red) handles the Atari 7800 entry. Like Javatari, the engine itself was solid out of the box — the integration work was about backing out a demo-style upstream UI and wiring our URL convention.

## Where we started

[JS7800](https://github.com/raz0red/js7800) is GPL-2.0, raz0red's port of the 7800-emulation core. The upstream demo page is a full app with header, cart-picker dropdown, drop-target div, leaderboard/snackbar messaging for high scores, and a controls toolbar under the canvas. None of it suits a single-game launcher.

## The chrome cleanup

Hide everything that isn't the canvas:

```css
.header, .controls, .drop__div { display: none !important; }
#snackbar, #errormsg, .message { display: none !important; }
#js7800__controls { display: none !important; }
```

The `#snackbar` and `.message` lines kill JS7800's toast/leaderboard messages — there's no high-score server in self-host, so the toast logic just throws fetch errors. Hiding the messages also hides those errors from the player.

Like with apple2js, the *DOM* elements stay — the bundle queries them at boot — but the CSS makes them invisible.

## The URL-param wiring

JS7800's URL convention is `?cart=<name>` (rather than `?game=`), and it looks up carts in its own internal table. Rather than fork the URL handler, `play.html` reads our `?game=<key>` from the URL, looks the key up in `games.json` to get the cart file path, then tells JS7800 to load that file directly via its own JS API.

The flow:

```js
const params = new URLSearchParams(location.search);
const key = params.get('game');
if (key) {
  // fetch games.json, get the cart path, point JS7800 at it
  // ...
}
```

## Layout

JS7800 renders to a canvas inside `#js7800__target`. We give it a content flex container, image-rendering: pixelated, and a shadow:

```css
#js7800__target canvas {
  box-shadow: 2px 2px 10px rgba(0, 0, 0, .7);
  image-rendering: pixelated;
}
```

Same shadow-then-bezel story as the rest of the bundles.

## Bundle layout

```
emulators/js7800/
├── play.html
├── js/                  ← JS7800 bundle scripts
├── controls.html
├── games.json
└── roms/
    └── *.a78            ← 7800 cart images
```

## Related

- [[Emulator-Javatari]] — sibling Atari machine
- [[Emulators]] — index
