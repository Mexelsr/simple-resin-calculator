# Genshin Impact Original Resin Timer

A lightweight, single-file HTML web application that calculates how much time is left until your Original Resin is completely replenished and displays a live ticking countdown timer.

## Features

- **Instant Live Countdown:** Enter any value from `0` to `200` to immediately reveal a real-time `HH:MM:SS` countdown timer.
- **Auto-Updating Resin Counter:** Automatically increments your displayed resin count every 8 minutes while the timer is active.
- **Exact Replenishment Timestamp:** Displays the exact local clock time when your resin will reach `200/200` (e.g., *Full at 4:32 PM* or *Full tomorrow at 1:15 AM*).
- **Zero Dependencies:** Built entirely with vanilla HTML, CSS, and JavaScript—no frameworks, build tools, or internet connection required.

## Calculation Logic

- **Maximum Cap:** `200` Original Resin
- **Replenishment Rate:** `1` Resin every `8` minutes (`480` seconds)
- **Full Recharge Time (`0` to `200`):** `26 hours, 40 minutes` (`1,600` minutes)

## Usage

1. Save the HTML code as `resin_timer.html`.
2. Double-click the file to open it in any modern web browser.
3. Type your current Original Resin amount into the input box to start the timer.
