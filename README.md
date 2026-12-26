# Cuby

A cube trainer in one HTML file. Paint your cube's stickers to match its real state, and Cuby works out a solution, then walks you through it one move at a time.

![Cuby in light and dark mode](screenshot.png)

## Puzzles

- 2×2
- 3×3
- 4×4
- Pyraminx

## Features

- **Two solving methods.** *Fast* finds a short solution (two-phase search, around 20 turns). *CFOP* solves the way speedcubers do — Cross → F2L → OLL → PLL — around 65 turns, labelled by stage so you can follow the method.
- **Step-by-step playback.** Play, pause, step forward and back, and change the speed. Each step shows the move and how far through the solution you are.
- **Paint mode.** Pick a colour and tap stickers to describe your cube, with a demo scramble and a reset.
- **Light and dark theme**, following your system setting, plus a manual toggle.
- **Colour-blind symbols** on the stickers, so faces can be told apart without relying on colour.
- **Sound** for turns and solves, with a mute toggle.
- Your cube, settings and progress are saved in the browser (localStorage).

No account, no tracking, no network calls. It runs fully offline once loaded.

## Run it

Open `index.html` in any modern browser. It is a single self-contained file with no build step and no dependencies.

## Android app

The [Releases](../../releases) page carries a signed APK (`Cuby-v1.0.0.apk`). It is a WebView wrapper around the same `index.html` (package `com.mina.cuby`). Because it is distributed here rather than through a store, Android will ask you to allow installing from unknown sources.

Each release notes the APK's SHA-256 so you can check the download.

## License

MIT. See [LICENSE](LICENSE).
