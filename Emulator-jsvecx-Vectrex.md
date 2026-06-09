# jsvecx — Vectrex

The Vectrex bundle is jsvecx (DrSnuggles), which is itself a fork of raz0red's port of Valavan Manohararajah's VecX. The integration is small but came with three sharp edges worth recording.

## Where we started

jsvecx ships a single-file `index.html` with the entire emulator inlined as a minified blob, plus a few support directories for cart catalogues. No `play.html` of our own — the upstream entry point already does what we need. The Vectrex bundle is one of the few without a thin wrapper layer.

## The URL pattern

jsvecx loads via `emulators/jsvecx/index.html?rom=Commercial/<Name>_<Year>` — no separate `play.html`. Cart paths use spaces (URL-encoded `%20`) and underscores around the year (e.g. `Commercial/Star%20Castle_1983`). Mine Storm is built into the Vectrex BIOS, so there's no `?rom=` param for it.

That's where the first awkwardness came in: the `?rom=...` value would resolve via the standard controls-link resolver to `gamedocs/jsvecx/Commercial/<Name>_<Year>.html` — ugly and fragile.

Fix: `fs.js` bat-links append `&game=<short-key>` (e.g. `&game=berzerk`, `&game=starcasl`, Mine Storm gets `?game=minestrm`). jsvecx parses `?rom=...` for cart loading and silently ignores `?game=`, so we get clean controls-link resolution without confusing the emulator.

## The `#menu` overlay that wouldn't go away

jsvecx's runtime opens `#menu` ~300 ms after every cart load — FPS counter, ROM picker, vol/lum/gamma sliders, button row, instructions, credits. Blocks the game view completely.

Fix: one CSS line appended to `index.html`:

```html
<style>#menu{display:none!important}</style>
```

That kills the panel. Side-effect: ESC and right-mouse-button no longer toggle a visible menu (they still toggle the JS state). The buttons inside — reset, pause, sound, fullscreen, sliders — are no longer reachable from inside the emulator. Browser equivalents cover the loss (page refresh, F11 fullscreen, tab mute), and the per-game gamedoc pages cover the controls.

## The focus-loss pause — couldn't fix from outside

jsvecx's window-blur handler calls its internal `stop()` and opens `#menu`. With `#menu` hidden, the user sees a frozen game with no obvious way to resume.

We tried the obvious fix:

```js
window.addEventListener('focus', () => {
  if (typeof start === 'function') start();
});
```

It silently no-ops. The runtime's `start` symbol lives inside the packed/obfuscated eval blob and isn't accessible as a window global. The listener fires; the function reference doesn't exist; nothing happens.

Documented workaround instead of fixing: added a "Focus-loss pause" note to `controls.html` and every gamedoc footer explaining: clicking away pauses; press <kbd>ESC</kbd> after refocusing the tab to resume. (ESC toggles `#menu` state internally, which calls `start()` on close.)

If we ever need to actually resume programmatically, the options are: patch the packed eval blob to expose `start` as a window property, or intercept the keypress dispatch and simulate ESC on focus. Neither has been attempted.

## Post-bundle-add orphan pass

When this bundle came in (07/06/2026), the orphan-prune pass removed `rtm/`, `seamless/`, `vectrex/`, `overlay_*` + 7 JS/CSS dependents — all upstream chrome the entry point never loads. Only `index.html` + `js/rtm.js` + `css/rtm.css` stay on the entry-point side.

## Bundle layout

```
emulators/jsvecx/
├── index.html          ← upstream entry, with our #menu-hider CSS appended
├── js/rtm.js
├── css/rtm.css
├── controls.html       ← documents the focus-loss workaround
├── Commercial/         ← cart images
│   └── *.bin
└── (no separate play.html — index.html does the work)
```

## Related

- [[Emulator-js99er-TI-99-4A]] — sibling vanilla-JS bundle
- [[Emulators]] — index
