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
| `shared.*` | `ZONES`, `zoneOf`, `offsetLabel`, `offsetRowLabel`, `localOffsetMin`, `zoneIdxForOffset`, `detectZoneIdx`, `parseZone`, `deriveZones`, `zoneTime`, `zoneCal`, `RESOLUTIONS`, `FPS`, `frames`, `formatTime`, `roundRect`, `pad`, `TAU` |
| `lcd` | Seven-segment renderer namespace; not a face |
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
