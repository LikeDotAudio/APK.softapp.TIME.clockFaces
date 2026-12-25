# Manual — Clock Faces

← [Wiki home](../README.md)

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

TIME.clockFaces holds the thirteen clock faces of the APK.audio OS and of SPOG. It has no page of its own. A user sees the faces in the OS clock. A developer imports them.

The screenshot shows each face, drawn once by its own `draw` function from `src/`, in headless Chrome.

![The thirteen clock faces, each drawn from the source files](../%F0%9F%93%B8Shots/all-faces.png)

| Face id | What you see |
|---|---|
| `digital` | A large red LED readout |
| `casio` | A silver wristwatch with a seven-segment display |
| `timeextreme` | A black and orange sports watch |
| `ledring` | Digits inside a ring of 60 second ticks |
| `analog` | A dial with 12-hour and 24-hour numbers |
| `flip` | A split-flap board |
| `bigben` | A tower dial with Roman numerals and no second hand |
| `nixie` | Glass tubes with glowing digits |
| `flu` | A vacuum fluorescent display |
| `cat` | A cat clock with a swinging tail and moving eyes |
| `horizontal` | A time ruler that slides past a fixed line |
| `watch` | A chronograph wristwatch with three small dials |
| `smith` | A small Smith chart dial |

## Use the faces in the APK.audio OS

1. Look at the clock in the taskbar. It shows plain text until you select a face.
2. Click the clock to open the Clock display.
3. Select a face. You can select a maximum of three styles.
4. Right-click the clock, or press and hold it, to float a clock window.
5. Drag the window by its title. Resize it from its corner.

The OS keeps your selection in the browser.

The full Smith Chart Clock is a different page. See the manual in the `Smith Chart/` folder.

## Use the faces in your code

1. Import `ALL_FACES` from `src/index.ts`.
2. Make a square canvas of side `S`.
3. Call `face.draw(context, S, { z, now, res, state })` on each animation frame.
4. Keep one `state` object for each window.

## Add a face

1. Create `src/<id>.ts` and export a `FaceDef` as the default.
2. Add the face to `ALL_FACES` in `src/index.ts`.
3. Run `npm ci` and `npm test`.
4. Run `node PODS/POD.THIN/OS/Footer/clock-faces/build-faces.mjs` from the monorepo root.

CAUTION: This repository has two checkouts in the monorepo. Commit in one, then update the other and run `npm run check:twins`.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| `npm test` says a face is missing | The face is not in `ALL_FACES` | Add it to `src/index.ts` |
| `npm test` fails on a colour | A face spells a hex, `rgba()` or `hsl()` value | Add the colour to `src/palette.ts` |
| The OS does not show a change | The bundle is old | Run `build-faces.mjs`, then rebuild the OS images |
| `check:twins` fails | The two checkouts are on different commits | Follow the routine in `scripts/check-twins.mjs` |
| The build stops on `FACE_API` | The contract version changed | Update the consumer first |

## Limits

- A face shows the current wall time only. It is not a stopwatch or a timer.
- Each zone is a fixed offset from one list. The list has no daylight saving rules.
- Fonts come from the computer, so digits can look different on each system.
- The `hmsf` frame count uses 30 frames per second. It is not a locked timecode.
