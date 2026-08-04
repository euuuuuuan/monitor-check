# Monitor Check — Display Acceptance Tool

**English** · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Français](README.fr.md) · [العربية](README.ar.md) · [বাংলা](README.bn.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [اردو](README.ur.md) · [Bahasa Indonesia](README.id.md)

A single-file tool for checking PC monitors, phones, and tablets **before the return window closes**. It needs no installation or account, makes no external requests, and stores results only in the current browser.

**▶ [Open Monitor Check](https://euuuuuuan.github.io/monitor-check/)**

## Test modes

Switch the target display at the top of the page. Progress and dates stay separate for each mode.

- **PC monitor — 14 steps:** dead pixels, backlight bleed, RGB and mixed colours, grey uniformity, gradients, grid, text, and motion
- **Mobile — 15 steps:** the shared patterns plus OLED 5% near-black, edge/notch safe-area guides, and a drawable 12×18 touch grid
- **Six manual checks per mode:** cables, ports, USB-C PD, exterior, heat, warranty, multitouch, brightness, variable refresh rate, rotation, screen protector, and burn-in policy

Existing `monitor-check-v2` PC records are migrated automatically to the PC mode in `monitor-check-v3` on first launch.

## Languages

The app and this README are available in 13 languages. The chosen app language is retained for later visits. If the primary browser language is unsupported, the app selects the first supported language in the browser preference list.

- 한국어, English, 日本語, 简体中文, हिन्दी, Español, Français
- العربية, বাংলা, Português, Русский, اردو, Bahasa Indonesia

Arabic and Urdu switch the entire page to right-to-left layout.

## What the browser can and cannot check

The browser can measure or assist with:

- Screen size × `devicePixelRatio`, fullscreen API availability, and orientation
- An approximate refresh rate and frame-timing variation using `requestAnimationFrame`
- Pointer events reaching each of the 216 cells in the touch grid
- Automatic pass recording when every touch cell responds on a coarse-pointer device

A web page on the device **cannot photograph or read the physical panel**. The browser only knows the frames it sent. Dead pixels, backlight bleed, OLED mura, burn-in, colour deviation, and real ghosting still require your eyes or a calibrated external camera or meter. Empty touch cells may also mean that you skipped them, so sweep the grid again before deciding the panel is faulty.

## Quick start

1. Select **PC monitor** or **Mobile**, then choose a language.
2. Clean the screen and disable automatic brightness, HDR, True Tone, Night Shift, and similar processing.
3. Warm a PC monitor for about 20 minutes and set browser zoom to 100%.
4. Select **Start fullscreen test**, then record each pattern as pass or issue.
5. On mobile, paint every touch-grid cell and recheck any gaps.
6. Complete the six manual checks, enter the return dates, and copy the report for your records.

| Key | Action |
|---|---|
| <kbd>→</kbd> / <kbd>Space</kbd> | Next screen |
| <kbd>←</kbd> | Previous screen |
| <kbd>P</kbd> / <kbd>1</kbd> | Record pass and continue |
| <kbd>F</kbd> / <kbd>2</kbd> | Record issue and continue |
| <kbd>H</kbd> | Show or hide instructions |
| <kbd>Esc</kbd> | End the test |

The instruction panel hides after four seconds so it does not cover the pattern. Select the screen to show it again.

## Main features

- Separate results, manual checks, and return dates for PC and mobile
- Pass / issue / not-applicable states and resume from the last unfinished step
- A safe midpoint decision date between receipt and the seller-confirmed deadline
- A verdict card and a copyable text report in the current language
- Keyboard and touch controls, responsive layout, and a fullscreen fallback
- No dependencies, analytics, external fonts, or server transmission

## Data and offline use

Language, mode, results, and dates stay only in the current browser's `localStorage`. Download the repository and open `index.html` directly to use it offline.

For a local server:

```bash
python3 -m http.server 4173
```

## License

MIT
