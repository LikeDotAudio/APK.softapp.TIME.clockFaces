# Character — Clock Faces

← [Wiki home](../README.md)

## What it cares about

It cares about two things that seldom go together: strict rules and playful looks. A face is a pure function with a tested contract. It can also be a cat.

## Voice

- A face file starts with what you will see: "Kit-Cat: wagging tail + shifting eyes over a belly clock." (`src/cat.ts:1`)
- "No second hand, as on the real clock." (`src/bigben.ts`, header)
- The cat has a "soft WHITE fuzz rim" that "breathes with the pendulum" (`src/cat.ts`).
- Owner quotes stay beside the code that answers them: "no sub second" and "the VFD should be in the frame" (`src/flu.ts:8`, `:52`).

## Odd choices, and why

| Choice | Reason in the code |
|---|---|
| Zones are offsets, not IANA names | Every clock reads off one list; the local zone is matched from the DST-aware browser offset (`src/shared.ts`) |
| Colour names are hue and lightness, such as `amber50` | "Names say what the colour IS" (`src/palette.ts`) |
| A nested radius is half of its parent | "Corner Law (LCARS.md §1.1)" (`src/casio.ts:14`) |
| Stopwatches are not faces | A face is correct with only the wall clock; a stopwatch needs a controller (`build-faces.mjs`) |
| The repository is mounted twice | The OS and SPOG each pin it; `check:twins` finds the copies by remote URL |

## Scars

- Two checkouts of one repository can drift. `scripts/check-twins.mjs` exists for that.
- The OS build once named its own list of faces. The list drifted when a face was added. It now takes `ALL_FACES` (`build-faces.mjs`).
- The fluorescent face once ran its digits past the glass. They now fit 86 % of the window.
- The Smith chart also exists as a full page, in its own repository, `Smith Chart/`.
