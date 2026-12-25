# Development ideas — Clock Faces

← [Wiki home](../README.md)

These are design ideas that the code shows. They are not a plan. Roadmap items live only in the monorepo `roadmap.htm`.

- **One author, many hosts.** A face draws into any square 2D context. The taskbar, a floating window and SPOG use the same file.
- **SPOG owns rendering; the OS shell owns editing.** City search and aliases stay in the shell (`build-faces.mjs`, "WHICH PROJECT OWNS WHAT").
- **A second contract, not a wider one.** A stopwatch or egg timer would need its own contract with a controller (`build-faces.mjs`).
- **Versioned contract.** `FACE_API` lets a consumer refuse a shape that it does not know.
- **Ratchets hold the rules.** The palette test keeps hex, `rgba()` and `hsl()` at zero outside `palette.ts` (ROAD-3449, ROAD-3463).
- **Resolution is a property of the frame.** A numeric face honours `res`, and may limit it, as the fluorescent face does.
