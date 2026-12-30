# CubeTimer

A self-contained, single-file 3x3x3 speedcubing timer with OLL/PLL tracking, WCA scrambles, an unfolded 2D cube preview, session statistics, and CSV import/export. Built to log personal 3x3x3 OLL/PLL solve data as clean CSVs for downstream analysis (all data stays local in your browser).

## Features

- **WCA 3x3x3 Scramble & 2D Unfolded Cube Preview:** Generates 20-move non-redundant scrambles (`U, D, R, L, F, B` with `""`, `"'"`, `"2"`) and renders a live 4x3 unfolded cube net (`U` White, `L` Orange, `F` Green, `R` Red, `B` Blue, `D` Yellow) to verify the scramble.
- **Stackmat-Style Spacebar Timer:**
  - Hold `Space` for `>= 0.3s` until the display turns green, then release to start.
  - Quick taps (`< 0.3s`) are ignored.
  - Press any key to stop; holding the stop key down does not re-trigger the next cycle.
- **Post-Solve Fast Entry:** Tag OLL (`1 Look` = `1l`, `2 Look` = `2l`, `Skip` = `skip`) and `PLL` immediately after each solve, or start the next solve right away.
- **Session Statistics & Solve History:** Tracks Total, Mean, Best, WCA Ao5, and WCA Ao12. Displays solves newest-first with inline editing for OLL, PLL, Time, and Date (`MM/DD/YY` or `YYYY-MM-DD`).
- **Persistence & CSV Import/Export:** Automatically saves to `localStorage` (`cubetimer_solves_v1`) and supports 5-column CSV export/import (`solve,oll,pll,time,date`) with Replace or Append modes.

## Keyboard Shortcuts (when no text input is focused)

| Key | Action |
| --- | --- |
| `Space` (hold 0.3s, release) | Start timer |
| Any key (while running) | Stop timer |
| `1` / `2` / `3` | Tag `1l` / `2l` / `skip` on active post-solve prompt |
| `Enter` (in PLL input) | Save and close prompt |
| `Backspace` / `Delete` | Remove last solve |

## Usage

Open `index.html` directly in any modern browser—no build step or server required.
