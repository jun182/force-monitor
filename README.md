# 🌸 Force Monitor ~ Kawaii Edition 🌸

*100% vibe coded with vscode copilot with model Claude Sonnet 4.0, without any shame, I won't apologize, when there ain't nowhere you can go, running away from pain when you've been victimized, tales from another broken home* 🌸

A small Arduino + Python setup that reads an **FC2231 amplified force sensor** over USB serial, shows it live in a kawaii
terminal, and records sessions to CSV. It started as a **SparkFun OpenScale** load-cell monitor (kept in `archive/`).

> **Status: v1.1, a prototype.** It reads the sensor, tares and logs fine, but the force numbers are only as right as the
> full-scale range you set (see [Limitations](#️-limitations-read-this)). Windows only. A rewrite (v2) is planned.

## 👨‍🔬 Author

**Johnny Hamnesjö Olausson**
📧 johnny.hamnesjo@chalmers.se
🏛️ Chalmers University of Technology, Department of Industrial and Materials Science

## 🔌 Hardware

- Arduino Uno R3, USB cable
- FC2231 sensor (TE FC22 series, 0.5–4.5 V amplified output), wired:

```
FC2231 VCC (red)    → Arduino 5V
FC2231 GND (black)  → Arduino GND
FC2231 OUT (yellow) → Arduino A0
```

## 🚀 Quick start (Windows)

1. Upload `arduino/fc2231_arduino_sketch/fc2231_arduino_sketch.ino` with the Arduino IDE.
2. `pip install -r requirements.txt`
3. Set `PORT` at the top of `fc2231_terminal.py` to your Arduino's COM port (default `COM5`).
4. Set your sensor's range (next section), then run `python fc2231_terminal.py`.

**Keys:** `c` = tare (zero, with no load on the sensor) · `e` = start/stop CSV recording · `q` = quit · Ctrl+C = stop and offer CSV export.

## 📏 Set your sensor's range

FC2231 sensors come in four ranges; the number is in the part number on the label (`FC2231-0000-XXXX-L`):

| Label code | Range   | `max_force_newtons` |
|-----------:|---------|--------------------:|
| `0010`     | 10 lbf  | 44.48               |
| `0025`     | 25 lbf  | 111.21              |
| `0050`     | 50 lbf  | 222.41              |
| `0100`     | 100 lbf | 444.82              |

Press `c` once to create `fc2231_calibration.json`, then edit `max_force_newtons` in it. The default of 100 N matches
**none** of these, so out of the box every force value is scaled wrong.

## ⚠️ Limitations (read this)

- **Force is computed from the datasheet line, not measured against a known weight.** Zero comes from tare; the slope comes
  from the range above. The datasheet allows ±5 % span between units and ±1 % non-linearity/hysteresis, so expect a few
  percent error until a known-weight calibration exists (planned for v2; the code for it in `fc2231_calibration_manager.py`
  is not wired up).
- **No negative forces:** readings below the tare point are clamped to 0.
- **Windows only** (`msvcrt` for keys, COM ports).
- **No temperature:** the sketch sends a fixed placeholder (23.5); v1.1 no longer shows or exports it.
- Untested beyond the original author's bench; there are no automated tests.

## 📈 CSV export

Press `e` to start recording, `e` again to stop; on Ctrl+C you're offered an export to `FC2231_Force_Data_<date>_<time>.csv`:

`Reading#, DateTime, Time, Voltage(V), Force(N), Force(g), Status`

Values are the median of the last 10 readings (the sketch sends about 10 per second).

## 📁 Files

- `fc2231_terminal.py`: the monitor
- `fc2231_calibration_manager.py`: tare + persistent calibration (`fc2231_calibration.json`, git-ignored)
- `arduino/fc2231_arduino_sketch/`: the Arduino sketch to use
- `FC2231_SYSTEM_GUIDE.md`: the longer development-era guide (partly out of date, see its note)
- `fc2231-datasheet.pdf`: TE FC22 datasheet
- `archive/openscale-system/`: the original SparkFun OpenScale version
- `archive/fc2231-development/`: GUI attempts, a simpler sketch, test scripts

## 🗂️ Versions

- **v1.0**: the September 2025 state, unchanged.
- **v1.1**: fixes only: this README (a bad merge had scrambled it), the Arduino sketch moved to the top level, tare no longer
  fails silently with the simple sketch, fake temperature removed from display/CSV, a range warning, the made-up sample CSV removed.

## 📄 License

GNU General Public License v3.0, see `LICENSE`.

🌸 *Designed with kawaii simplicity and precision* 🌸
