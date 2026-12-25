# Contracts — Clock Faces

← [Wiki home](../README.md)

This library has no topic, route, port or setting. Its contracts are TypeScript exports, one OS manifest and two tests.

## The face contract (`FACE_API = 1`, `src/shared.ts:155`)

```ts
type FaceDraw = (g: CanvasRenderingContext2D, S: number, c: FaceCtx) => void
interface FaceCtx { z: Zone; now: number; res: Resolution; state: FaceState }
interface FaceDef { id; label; short; order?; fit: [w, h]; lightBg?; draw: FaceDraw }
interface Zone { label: string; offsetMin: number }
```

| Type | Kept at |
|---|---|
| `FaceState` | `src/shared.ts:158` |
| `FaceCtx` | `src/shared.ts:161` |
| `FaceDraw` | `src/shared.ts:168` |
| `FaceDef` | `src/shared.ts:171` |

`now` is a `performance.now()` value for animation. The time of day comes from `zoneTime(z)`. `FACE_API` changes only when a consumer must adapt. A new face or a new optional field does not change it.

## Exports (`src/index.ts`)

| Export | Meaning |
|---|---|
| `ALL_FACES` | The 13 faces, in `order` |
| flat re-export of `shared.ts` | `ZONES`, `WEEKDAY3`, `FACE_API`, `zoneOf`, `offsetLabel`, `offsetRowLabel`, `localOffsetMin`, `zoneIdxForOffset`, `detectZoneIdx`, `parseZone`, `deriveZones`, `zoneTime`, `zoneCal`, `RESOLUTIONS`, `FPS`, `frames`, `formatTime`, `roundRect`, `pad`, `TAU` |
| `lcd` | Seven-segment renderer namespace (`drawDigit`, `drawLcd`, `lcdWidth`, `LcdStyle`); not a face |
| each face by name | `analog`, `bigben`, `casio`, `cat`, `digital`, `flip`, `flu`, `horizontal`, `ledring`, `nixie`, `smith`, `timeextreme`, `watch` |

`parseZone` accepts a zone code, a city name, an offset such as `+5:30`, or `UTC` / `GMT`. Any other label gives the local zone.

## Resolutions

| id | Format |
|---|---|
| `hm` | `HH:MM` |
| `hms` | `HH:MM:SS` |
| `hmsf` | `HH:MM:SS:FF`, 30 frames per second |

The `flu` face shows whole seconds at most, even for `hmsf` (`src/flu.ts:8`).

## The OS bundle contract

`PODS/POD.THIN/OS/Footer/clock-faces/build-faces.mjs` bundles `src/index.ts` and sets these globals:

`OS.clockFaceApi`, `OS.clockFaces`, `OS.clockZones`, `OS.clockResolutions`, `OS.clockLocalZoneIndex`, `OS.clockOffsetLabel`, `OS.clockOffsetRowLabel`.

The build stops if `FACE_API` is not 1.

## Colour contract

Every colour is a `PAL.<name>` from `src/palette.ts`. Use `alpha(colour, a)` for opacity. It returns a CSS `color-mix()` value, so the canvas needs a browser that parses it.

## OS manifest (`display.json`)

`name` `Time Clockfaces`, `category` `TIME`, `tech` `folder`: a catalogue entry with no page.

## Tests

| Command | Checks |
|---|---|
| `npm test` | Strict TypeScript; every face file is in `ALL_FACES`; unique ids; UI order; each face draws at each resolution; no colour outside the palette |
| `npm run check:twins` | Both monorepo checkouts are on one commit |

## Face table

`ALL_FACES` order is `order` ascending; equal values keep the list order in `src/index.ts`.

| id | label | short | order | fit | Kept at |
|---|---|---|---|---|---|
| `digital` | ◷ Digital | H:M | 10 | 0.92 × 0.52 | `src/digital.ts:22` |
| `casio` | ⌚ Clasio | CSIO | 15 | 1 × 1 | `src/casio.ts:69` |
| `timeextreme` | ⌚ Time-Extreme | TX-X | 17 | 1 × 1 | `src/timeextreme.ts:89` |
| `ledring` | ◷ LED Ring | RING | 20 | 1 × 1 | `src/ledring.ts:42` |
| `analog` | ◴ Analog | ANLG | 30 | 1 × 1 | `src/analog.ts:47` |
| `flip` | ▤ Flip | FLIP | 40 | 0.96 × 0.5 | `src/flip.ts:86` |
| `bigben` | ☒ Big Ben | BEN | 50 | 1 × 1 | `src/bigben.ts:98` |
| `nixie` | 🪔 Nixie Tube | NIX | 55 | 1 × 1 | `src/nixie.ts:147` |
| `flu` | 💡 VFD Fluorescent | FLU | 58 | 1 × 1 | `src/flu.ts:104` |
| `cat` | ◕ Cat | CAT | 60 | 0.54 × 1.06 | `src/cat.ts:94` |
| `horizontal` | 📏 Horizontal Ruler | HORIZ | 60 | 1 × 1 | `src/horizontal.ts:136` |
| `watch` | ⌚ Luxury Chronograph Watch | WATCH | 65 | 1 × 1 | `src/watch.ts:223` |
| `smith` | ◎ Smith Chart | SMTH | 90 | 1 × 1 | `src/smith.ts:100` |

## Data contracts

| Contract | Value | Kept at |
|---|---|---|
| Zone catalogue row | `ZoneDef { off, code, codes, cities }`, offsets in minutes east of UTC, -720 to 840 | `src/shared.ts:21` |
| Ambiguous codes | `CST` is both -360 and 480; `parseZone('CST')` gives -360, the first match | `src/shared.ts:30`, `:50`, `:91` |
| `parseZone` order | code or `codes` part; then city text (3 characters or more); then `+H[:MM]` offset; then `utc`/`gmt`/`zulu`; then local zone | `src/shared.ts:89` |
| `deriveZones` | each source `label`; with no source, the local zone and UTC | `src/shared.ts:102` |
| Flip state | `state.flip = { cards: {shown, from, t}[], last }`, 520 ms flip | `src/flip.ts:9` |
| `check:twins` result | exit 1 when checkouts have different `HEAD`; exit 0 when standalone, when fewer than two checkouts exist, or when only a parent pin differs; checkouts are found by `origin` URL in every `.gitmodules` | `scripts/check-twins.mjs:19` |
| Submodule | `Smith Chart/` is `APK.softapp.TIME.SmithChart`; it keeps its own contracts | `.gitmodules` |

## Stored values that depend on these faces

| Contract | Value | Kept at |
| --- | --- | --- |
| Face `id` | The OS stores it in `localStorage` (`apkos_clock_face`, `apkos_clock_faces_multi`, `apkos_clock_float`). Do not rename an id | `PODS/POD.THIN/OS/Footer/clock-faces/render-tray-clock.js:22`-`30`, `clock-float.js:15` |
| Zone index | The OS stores the position in `ZONES` (`apkos_clock_zone`). Do not reorder `ZONES` | `render-tray-clock.js:23`, `:153` |
| Bundle | `spog-clock-faces.js`: one IIFE script, ES2020, made with esbuild | `build-faces.mjs` in the same folder |

## Audit coverage

Line-by-line audit. Read: `README.md`, `.gitignore`, `.gitmodules`, `display.json`, `package.json`, `tsconfig.json`, `scripts/check-twins.mjs`, all 17 files in `src/`, `test/faces.test.mjs`, `test/palette.test.mjs`, and the consumer `build-faces.mjs`. Not read: `package-lock.json` (lock file), `.gitkeep` (empty). The `Smith Chart/` submodule has its own contracts page.
