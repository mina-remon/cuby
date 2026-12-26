# Cube Solver

An Android app that solves your cube. Point the camera at it, and Cube Solver reads the stickers, works out a solution and walks you through the moves one at a time. It runs fully offline.

![Cube Solver home screen](screenshot.png)
*The home screen: pick your puzzle and size, then Solve, Timer, Learn or Library.*

## Puzzles

- 2×2
- 3×3
- 4×4
- 5×5
- Pyraminx

## How it works

- **Camera capture.** Point the phone at the cube and the app scans each face, matching the sticker colours. You can also paint the colours in by hand.
- **Native solver bridge.** The page hands the cube to the app's native solver and gets the moves back, so solving stays quick on the phone. In a browser, where that bridge is missing, it falls back to solving in the page.
- **Step-by-step playback.** Play, pause, step forward and back, and change the speed. Each step shows the move and how far through the solution you are.
- **Scrambles, a timer, daily challenges and beginner lessons**, plus a daily reminder you can switch on.
- **Fully offline.** No account, no tracking, no network calls. Saved solutions, statistics, streak and settings stay on the device.

![A solution played back step by step](solve.png)
*A 3×3 solved in 21 moves, one step at a time, with every move explained.*

![Learn to solve](learn.png)
*The beginner method, with each algorithm ready to watch on the cube.*

## Android app

The [Releases](../../releases) page carries the current APK, `Cube-Solver-v2.0.0.apk`. Because it is distributed here rather than through a store, Android will ask you to allow installing from unknown sources the first time you install it.

Each release notes the APK's SHA-256 so you can check the download.

## Run it in a browser

Open `index.html` in any modern browser. It is a single self-contained file with no build step and no dependencies. Without the app's native bridge the camera button opens a file picker instead of the camera, so you can scan from a photo.

## License

MIT. See [LICENSE](LICENSE).
