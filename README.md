# FFXI Nyzul Helper

**English** | [日本語](README.ja.md)

A single-file web app for **FINAL FANTASY XI Nyzul Isle** that combines an **ordered lamp helper** and a **30-minute timer**.

No external libraries or build step are required—just open `index.html` in your browser. It uses a dark-theme UI designed for phones and tablets.

## Features

### Lamp Order Helper
- Supports **3, 4, or 5 lamps** with 6, 24, or 120 possible orders.
- **Auto-suggested order**: Try 1 starts in discovery order (`A → B → C…`). From Try 2 onward, it suggests the next order that minimizes the worst-case number of remaining possibilities, breaking ties by the sum of squared bucket sizes.
- **Confirmed lamps**: Lamps whose positions are confirmed show a `FIXED` badge and start pre-marked as `○ LIT`.
- **Possibilities matrix**: Displays remaining possibilities for each position as `★ Fixed`, `○ Possible`, or `・ Out`.
- **History navigation**: Shows attempts newest-first with `⏮ Start`, `◀ Back`, and `Next ▶`. `⏮ Start` keeps history intact so you can recover with `Next ▶` if tapped by mistake.
- **Conflict detection**: Warns when 0 possibilities remain so you can step back with `◀ Back` and fix the previous result.

### 30-Minute Timer
- Start, pause, resume, and reset the timer. Reset asks for confirmation.
- Switch between **Remaining (30m)** and **Elapsed** modes. Overtime is shown as `+MM:SS`.
- **Time adjustment**: Adjust elapsed time by `−5m`, `−1m`, `+1m`, or `+5m` if you started the timer late.
- **Alert chimes**: Uses Web Audio to chime at 10m, 5m, 3m, 1m, and 0m remaining, with a test chime button in Settings. When enabled, chimes also play when the order is found, all lamps are lit, or a conflict occurs.
- **Screen wake lock**: Keeps the screen awake automatically while the timer is running on supported browsers.

### Customization & Language
- Switch between **日本語** and **English**. On first load, the language is detected from your browser settings.
- Switch symbol styles between `A / B / C / D / E` and `1 / 2 / 3 / 4 / 5`.
- Add short notes up to 6 characters per lamp, using quick tags such as `Entry`, `Back`, `N`, `S`, `E`, and `W`.
- Toggle the confirmation dialog shown when switching lamp counts with existing history.

## Getting Started

1. Clone this repository or download `index.html`.
2. Open [index.html](index.html) in your browser.

No server or build tool is needed. You can also deploy it to any static hosting service.

## Usage

### Lamp Order
1. Select **3 Lamps**, **4 Lamps**, or **5 Lamps** at the top.
2. On Try 1, press the lamps as you discover them: `A → B → C…`. Optionally add location notes from **Labels**.
3. After pressing all lamps, tap only the lamps that stayed lit to mark them `○ LIT`, then hit **Record & Next**.
4. From Try 2 onward, follow the suggested order and record each attempt the same way.
5. Once all lamps light up, tap **Next Floor (Start)** to return to Try 1. The timer keeps running.

### Timer
- Use the **Start / Pause / Resume** button in the top-right header.
- Tap the timer display or the gear icon to open **Settings** for language, display mode, time adjustments, alert chimes, confirmation dialog, and timer reset.

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `1` – `5` | Toggle lit/off by position |
| `A` – `E` | Toggle lit/off by lamp label |
| `Enter` | Record & Next, or return to Start when cleared |
| `←` / `Backspace` | Step back |
| `→` | Step forward |
| `Home` | Jump to start |

Shortcuts are disabled while a dialog is open or an input field is focused.

## Data Storage

Attempt history, lamp notes, settings, and timer state are saved automatically in your browser's `localStorage`. No data is sent to any server.

## Notes

- Screen Wake Lock requires a supported browser over HTTPS or a local context such as `localhost`.
- Alert chimes use the Web Audio API and require a prior user gesture, such as clicking Start or Play test chime, before browsers allow playback.

## License

[MIT License](LICENSE)
