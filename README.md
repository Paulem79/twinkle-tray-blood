<p align="center">
  <img src="src/assets/logo.png" width="128px" height="128px" alt="Twinkle Tray Blood logo">
</p>
<h1 align="center">Twinkle Tray (Blood edition)</h1>

A fork of [Twinkle Tray](https://github.com/xanderfrangos/twinkle-tray) by Xander Frangos, rewritten as a small native Windows app in [Blood](https://github.com/anomalyco/blood), without Electron. It adjusts the brightness of your monitors from the system tray.

On one laptop with an external monitor, it ran as a single process using about 5 MB of private memory, against five processes and about 287 MB for the Electron app. It used no measurable CPU while idle.

## Features

- Flyout with one set of sliders per display (left-click the tray icon).
- Brightness, contrast and volume on DDC/CI monitors.
- Brightness of a laptop's built-in panel.
- Mouse wheel over the tray icon (brightness of all displays, 2% steps) or over any slider.
- Right-click menu: refresh displays, start with Windows, quit.
- Refreshes displays when one is plugged in, and re-applies your levels after sleep.

The interface is in French only.

## Not ported from Twinkle Tray

Hotkeys, time and sun based adjustments, idle detection, light sensors, HDR, custom VCP features, display renaming and ordering, linked sliders, Apple Studio displays, light theme and Mica, command line arguments, automatic updates and translations. For any of these, use the [original app](https://github.com/xanderfrangos/twinkle-tray).

## Build

There are no prebuilt releases. You need 64-bit Windows 10 or 11 with:

- [Blood 0.0.28](https://github.com/anomalyco/blood/releases/tag/v0.0.28). Blood is pre-alpha, so other versions may not compile this code.
- LLVM (`winget install LLVM.LLVM`), for `clang` and `lld-link`.
- Visual Studio C++ Build Tools and the Windows SDK.

```powershell
$env:Path += ";C:\Program Files\LLVM\bin"
cd blood
blood test
New-Item -ItemType Directory -Force dist
blood build twinkle.main --release -o dist\TwinkleTrayBlood.exe
Copy-Item app.ico dist\
.\dist\TwinkleTrayBlood.exe
```

Keep `app.ico` next to the executable. Quit the original Twinkle Tray first, so that the two apps do not control the same displays.

## Compatibility

External monitors need DDC/CI, which may be disabled by default in the monitor's own menu. Some docks and VGA/DVI connections do not carry it.

## Repository layout

- `blood/`: the native app.
- `src/`, `resources/`: the original Electron app, kept for reference. Only its logo was changed.

## Credits

Twinkle Tray was created by [Xander Frangos](https://github.com/xanderfrangos) and its contributors.

## License

Copyright © 2020 Xander Frangos

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
