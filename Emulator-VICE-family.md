# EmulatorJS + VICE — the whole Commodore family

The VICE-family bundle was the first time we leaned on [EmulatorJS](https://emulatorjs.org) as a host framework instead of integrating a standalone emulator. Six sub-systems (VIC-20, MAX, C64, C16, Plus/4, C128) share one copy of EmulatorJS and four VICE libretro cores in `emulators/_shared-ejs/`. Every gotcha listed below was paid for at least once.

> The PET originally rode along as a seventh sub-system on `vice_xpet`, but libretro-vice ships PET with a hardcoded Business UK keyboard mapper that no `vicerc` resource can override — the symptom was `Enter` producing `P` and letters scrambled. We migrated PET out to Thomas Skibo's standalone emulator in June 2026; see [[Emulator-pet2001-Skibo]] for the full story.

## Where we started

EmulatorJS supports the full VICE family through its libretro core mirror. Mirror the `vice_x64-legacy-wasm.data` blob, point `EJS_core = 'vice_x64'` at it, and you'd expect a working C64. The shape of the work was right; the details took a week.

## The "calling home" problem

EmulatorJS bootstrap fires `fetch("https://cdn.emulatorjs.org/stable/data/version.json")` on every page load — a passive "newer version exists?" log line. Failing gracefully when blocked is good behaviour, but a static GitHub Pages site shouldn't be making that call at all.

The function lives in `ejs/data/src/emulator.js`. The fix was one line:

```js
checkForUpdates = function() { return; };
```

Apply it once in the shared framework. Done.

## The "no-game / bare boot" trap

Setting `EJS_startOnLoaded = true` without setting `EJS_gameUrl` should drop the user at a BASIC `READY.` prompt. It doesn't. EmulatorJS gets stuck on "Download Game Core" forever, because `download(undefined, ...)` resolves to `undefined`, then `startGameFromDownload(undefined)` throws inside an async IIFE — silently.

The workaround is to ship a tiny placeholder PRG that VICE autostarts. The bytes are `01 08 00 00`: BASIC start address `$0801` followed by an end-of-BASIC marker. VICE autostart RUNs the empty program and immediately drops to `READY.`. The same trick works on every machine in the family, but each one needs the right BASIC start address:

| Machine | Bytes |
|---|---|
| C64, VIC-20 (BASIC v2) | `01 08 00 00` ($0801) |
| Plus/4, C16 (BASIC 3.5) | `01 10 00 00` ($1001) |
| C128 (BASIC 7.0) | `01 1C 00 00` ($1C01) |

The 4-byte stub leaves a faint `RUN` line and a doubled `READY.` on screen. We tried six fixes — disabling VICE autostart, patching EJS to skip the URL, persisting `EJS_disableLocalStorage`, a `10 PRINT CHR$(147)` BASIC stub, a `10 SYS <reset-vector>` cold-reset stub — and each one broke a different VICE machine. The reset-vector trick worked perfectly on C64 but killed the PET stone dead. After a day of this, the verdict was: "an extra RUN command never killed anyone." We shipped the stub.

## The `localStorage` ambush

`EJS_defaultOptions` is overridden by persisted user settings. First-visit values get written to `localStorage['ejs-<gameId>-settings']` and IndexedDB `EJS_CFG`, and on subsequent visits *those* win. Changing `EJS_defaultOptions` in `play.html` has zero effect until storage is cleared:

```js
localStorage.clear(); indexedDB.deleteDatabase('EJS_CFG'); location.reload();
```

Critical when iterating on options. Once shipping, irrelevant to users — but mid-development, the cause of an embarrassing amount of "this fix isn't working" panic.

## The `-legacy-` core variant

EJS picks `-legacy-<arch>-wasm.data` as the default core variant. The non-legacy variant only gets picked if a per-core `ejs/data/cores/reports/<core>.json` is shipped, which we don't. Mirror only the non-legacy file and EJS 404s on it, then silently falls through to `cdn.emulatorjs.org/nightly/data/cores/<core>-legacy-wasm.data` with a "FAILSAFE, NOT OFFICIALLY SUPPORTED" warning in console. Always mirror the `-legacy-` variant.

## The `EJS_DEBUG_XX` workaround

The mirrored `emulator.min.js` from `cdn.emulatorjs.org/stable/data/` is *not* shipped as an ES module — no `export default` — but `loader.js` uses dynamic `import()` and reads `module.default`. Appending `export default EmulatorJS;` makes the file syntactically valid as ESM (node `--check` passes) but breaks at runtime because the bundle relies on non-strict-mode behaviour. Stick with `EJS_DEBUG_XX = true` — that path loads `src/emulator.js` (proper ESM with imports of 12 sibling modules, ~750 KB unminified). Not ideal, but works. **Don't strip `data/src/`** in any orphan-pruning pass — it's load-bearing.

## The VICE libretro options nobody documents

When debugging option issues, read the browser console first. The core logs `invalid core value X for Y` for any silently-rejected option. Saved hours by spotting this only after extensive grepping.

- **`vice_drive_sound_emulation` is a percentage**, not on/off. Accepted values are `disabled`, `5%`, `10%`, … `100%` in 5% steps. Default is `20%`. Setting `'enabled'` is silently rejected. (Earlier libretro-vice builds went up to `1000%`; the May 2026 build caps at `100%`. Our value is now `'100%'`.)
- **Warp-during-autoload is `vice_autoloadwarp`**, not `vice_autostart_warp`. The latter looks plausible from libretro docs but is silently ignored.
- **Warp mutes drive sound.** The core help string says so. If you want audible boot, accept the ~30 s real-time IEC load. We chose audible for the C64 — the chunking 1541 is part of the experience.

## The "typed keys don't work" disaster

EJS's default for "Direct Keyboard Input" is `disabled`, which routes typed keys through `keyChange()` to map them to RetroPad gamepad buttons. Symptom: pressing letters/numbers/arrows on the C64 produces random joystick motion or fire, not typing. Most Plus/4 titles and any keyboard-heavy game are unusable in this mode.

The fix:

```js
window.EJS_defaultOptions = {
  ...,
  'keyboardInput': 'enabled',       // typed keys → VICE keyboard callback
  'altKeyboardInput': 'enabled',    // Left Alt → C= key, not browser menu
  'vice_joyport_type': '1'          // Numpad → VICE joystick port
};
```

Keyboard typing and numpad-joystick coexist because they listen on disjoint key sets. Hybrid games (Last Ninja: joystick + F-keys for items, Elite: joystick flight + 20 letter commands) work end-to-end on the unified fix.

## The `Esc` key trap

Browsers capture `Esc` to exit pointer-lock or fullscreen *before* the libretro keyboard callback can see it, so a real `Esc` never reaches VICE as RUN/STOP. The fix lives at `emulators/_shared/genx-vice-softkeys.js` — three layered fallbacks:

1. Scroll Lock keydown (Windows + Linux PC keyboards)
2. Pause/Break keydown (PC keyboard backup)
3. A top-left RUN/STOP soft button (macOS, ChromeOS, touch — no Scroll Lock key)

All three dispatch a synthetic Escape keydown. Synthetic events bypass the browser's Esc-capture because they aren't real user gestures, so they reach VICE cleanly.

## The C128 framebuffer hack

VICE x128 reports a 856×288 framebuffer regardless of which video chip is active (VIC-IIe or VDC) — the buffer packs space for both. Even with a 4:3 container, the visible content is letterboxed top + bottom. `vice_crop` is no help (`'enabled'` is rejected as an invalid value for x128).

The fix was a CSS-only hack that mimics how a real C128 monitor stretched the VDC's 640×200 framebuffer to fill its 4:3 CRT via non-square pixels:

```css
#game canvas {
  transform-origin: 50% 50%;
  transform: scale(1.01) scaleY(calc(2.784 / 1.333));   /* ≈ 2.088 */
}
```

The content area stretches to fill the 4:3 hole and the previously-empty letterbox bars stretch into `overflow: hidden`. The C128 content fills the frame edge-to-edge, characters end up slightly taller than wide — authentic to VDC's display. (The leading `scale(1.01)` is the same +1% fill nudge the other five machines apply; on C128 it just composes with the `scaleY`.)

*Pre-existing bug, unrelated to the display hack:* the `vice_x128` core currently cold-boots to uninitialised-RAM garbage rather than the BASIC 7.0 banner — identical on the live site, so it's a core/boot issue to chase separately, not a regression from the bezel or the framebuffer hack.

## The per-game model override pattern

When a single sub-system needs different VICE models per title (C128 VIC-IIe vs VDC per game), `games.json` carries an optional `video` field per entry and `play.html` reads it. The gotcha: in the existing `play.html`, the `game` variable is declared *inside* the `if (key) { ... }` block. Moving the `let game = null;` declaration above the `if` is mandatory or you get a silent ReferenceError inside the async IIFE.

## Reuse across the family

Every VICE-family bundle uses the same play.html, the same EmulatorJS framework, and the same `_shared-ejs/` core directory. Only `EJS_core` and `games.json` change:

| Bundle | `EJS_core` | Core file |
|---|---|---|
| VIC-20 | `vice_xvic` | `vice_xvic-legacy-wasm.data` |
| MAX, C64 | `vice_x64` | `vice_x64-legacy-wasm.data` |
| C16, Plus/4 | `vice_xplus4` | `vice_xplus4-legacy-wasm.data` |
| C128 | `vice_x128` | `vice_x128-legacy-wasm.data` |

Six bundles, four cores, one EmulatorJS copy. Total VICE-family storage is ~11 MB (8.5 MB shared + 6 × ~250 KB bundle-specific) instead of ~22 MB if every bundle carried its own framework.

## CRT bezel — one monitor for the whole family (13/06/2026)

All six machines share a single `Commodore.png` bezel — the **1084S** monitor (1223×1104), keyed to a transparent screen hole. Because they're all one shared `play.html` shape, one bezel + one set of hole coordinates does the lot. Same EmulatorJS player-in-hole recipe as [[Emulator-Stella]]: drop the EJS player div (`#game`) into the hole and let EJS draw into it.

```
.bezel-wrap  (1223×1104, aspect of Commodore.png)
  .screen-bg (black backdrop, slightly LARGER than the hole — stops the
              wallpaper bleeding through the cutout's soft edge)
  #game      (the EJS player at the measured hole: 12.3% / 12.5% / 76.0% × 63.9%)
  .bezel-img (Commodore.png on top, transparent screen hole)
```

The hole is ~4:3, so the canvas fill is gentle:

```css
#game canvas { height: 100% !important; transform: scale(1.01); }
```

`height: 100%` closes EJS's tiny letterbox; `scale(1.01)` is a +1% nudge to seat the picture in the glass with no border gap. **C128 is the exception** — it swaps the plain `height: 100%` for its [framebuffer `scaleY` hack](#the-c128-framebuffer-hack), with the `scale(1.01)` composed in front.

One layout wrinkle worth noting: the VICE bundles inject a NumLock-off warning banner and a RUN/STOP softkey button, both `position: fixed`, so they sit above the flex-centred bezel without disturbing it.

## Bundle layout

```
emulators/_shared-ejs/
└── ejs/data/
    ├── src/         ← runtime-required, do not strip
    ├── cores/       ← 4 VICE cores + gearcoleco + FCEUmm
    └── …

emulators/c64/        (and vic20, max, c16, plus4, c128)
├── play.html         ← ~70 lines; sets EJS_* globals, injects loader.js
├── controls.html
├── games.json
└── games/
    ├── empty.prg     ← 4-byte BASIC entry stub
    └── *.d64 / *.prg / *.crt
```

## Related

- [[Emulator-pet2001-Skibo]] — the PET migrated out of the VICE family
- [[Emulator-gearcoleco-ColecoVision]] — same EJS framework, different libretro core
- [[Emulator-EmulatorJS-NES-FCEUmm]] — same EJS framework, NES via FCEUmm
- [[Emulators]] — index
