# Jaw Force Challenge Leaderboard

A live classroom leaderboard for the McKibben-muscle jaw project. Each team's load cell sensor sends its readings to a web page, every squeeze of the jaw is saved automatically, and the results appear instantly on the projector.

Built by the Soft Robotics Clinic, Fall 2026: Chidera Anyanwu, Brandon De La Puente, Blanca Rivera, Kieran McGovern, Gabriella Pagano, David Weaver.

**Start here: [JAWS Project page](https://pagano770.github.io/Jaws-Leaderboard/guide.html)** (every tool, link and file on one page)

- **Scoreboard (projector):** https://pagano770.github.io/Jaws-Leaderboard/
- **Team station:** https://pagano770.github.io/Jaws-Leaderboard/#station
- **Muscle characterization (fit + predicted force):** https://pagano770.github.io/Jaws-Leaderboard/tools/muscle-characterization.html
- **Muscle pressure graph (pressure over time, leak rate):** https://pagano770.github.io/Jaws-Leaderboard/tools/muscle-pressure.html
- **Jaw force calculator:** https://pagano770.github.io/Jaws-Leaderboard/tools/jaw-calculator.html
- **Lift test (work in, work out, efficiency):** https://pagano770.github.io/Jaws-Leaderboard/tools/lift-test.html

For a separate board per class period, add `?class=` to both links, for example `…/Jaws-Leaderboard/?class=s3` and `…/Jaws-Leaderboard/?class=s3#station`.

## What it does

- Reads the sensor directly in the browser. No software to install on the laptops.
- Saves each squeeze automatically. When the force passes the threshold (2 N by default), the page tracks the peak and saves it when the jaw lets go.
- Ranks teams three ways:
  - **Strongest bite:** each team's single best squeeze
  - **By orientation:** average force for every generic jaw orientation (A–G) and the human and cat jaws, plus a class average that shows which orientation works best
  - **Calculated vs. measured:** how close each team's moment-equation prediction came to the load cell
- Up to 10 teams, which can name themselves from the station page.
- Updates live on every screen through a free Firebase database.

## How it works

```
Load cell → HX711 amplifier → Arduino Uno ──USB──> Team station page (Chrome) ──> Firebase ──> Scoreboard
```

## Jaw force calculator

`tools/jaw-calculator.html` works out each team's predicted jaw force in the browser, with no sign-in: muscle force, torque (cross product), the moment balance, uncertainty from partial derivatives, the best muscle angle, and a least-squares muscle coefficient from the team's squeezes. "Show the math" lists every step with the team's numbers. It can load a team's squeezes from the leaderboard and send the calculated forces to the "Calculated vs. measured" board. Teams' numbers are saved in their own browser.

It uses the same equations as `jaw_force_app.m`, the MATLAB version, which still works in desktop MATLAB (R2020b or newer) for anyone who wants it.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole website: scoreboard and team station in one page |
| `jaw_force_sensor.ino` | Arduino code, uploaded to every team's Uno. Keep it in a folder named `jaw_force_sensor` when opening it in the Arduino IDE |
| `tools/jaw-calculator.html` | Jaw force calculator (see above) |
| `jaw_force_app.m` | MATLAB version of the calculator, for desktop MATLAB |
| `guide.html` | The project guide page: links to everything |
| `tools/muscle-characterization.html` | Muscle fit, predicted force, and model export to the jaw calculator (Stage 1) |
| `tools/force-pressure.html` | Old link; forwards to the characterization page |
| `arduino/muscle_force_pressure/` | Arduino logger for pressure and force together (Stage 1) |
| `tools/muscle-pressure.html` | Leak test: pressure over time, peak, and leak rate |
| `tools/lift-test.html` | Lift test: energy in (∫P dV), work out (mgΔh), efficiency, hysteresis loss |
| `arduino/muscle_pressure_logger/` | MPRLS pressure recorder for the UNO R4 WiFi (prints DATA lines) |
| `database.rules.json` | Security rules to paste into Firebase |
| `SETUP.md` | Step-by-step setup and classroom instructions |
| `README.md` | This page |

## Muscle characterization (Stage 1)

To measure how much force the muscle makes at each pressure and length:

1. Upload `arduino/muscle_force_pressure/muscle_force_pressure.ino`. First set your HX711 pins, load cell factor (in newtons) and pressure-sensor calibration at the top.
2. In the Serial Monitor (115200 baud, "Newline"): `t` to zero, `c12` to set the contraction in mm, `h` at each syringe step, `n` for a new trial.
3. Paste the output into the [Muscle characterization page](https://pagano770.github.io/Jaws-Leaderboard/tools/muscle-characterization.html), which fits F = P(c₁ − c₂ε), predicts force, and saves the model for the jaw calculator.

To check the muscle holds air, upload `arduino/muscle_pressure_logger/muscle_pressure_logger.ino` (UNO R4 WiFi + Adafruit MPRLS; install the "Adafruit MPRLS Library"), type `r`, push and hold the syringe, and paste the DATA line into the [Muscle pressure graph](https://pagano770.github.io/Jaws-Leaderboard/tools/muscle-pressure.html).

## Getting started

Full instructions are in [SETUP.md](SETUP.md). In summary:

1. Wire each load cell to an HX711 and Arduino Uno, and upload `jaw_force_sensor.ino`.
2. Create a free Firebase Realtime Database, paste in `database.rules.json`, and add the Firebase settings to the top of `index.html`.
3. Open the team station on each laptop, connect the sensor, and calibrate it once with a known mass.
4. Open the scoreboard on the projector and start testing.

Until the Firebase settings are added, the page works but results stay on the computer that recorded them, and the status shows **This computer only**.

## Requirements

- **Team stations:** Chrome or Edge on a laptop or desktop (needed to read the sensor over USB)
- **Scoreboard:** any modern browser, including phones
- **Jaw force calculator:** any modern browser
- **Arduino library:** "HX711 Arduino Library" by Bogdan Necula
