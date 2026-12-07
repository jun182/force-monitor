# Board force-monitor (2026-12-07)
Resume: v1.1 is released (legacy reference); next is the v2 rewrite below, starting with the open questions. Nothing of v2 is built.

## Open
- v2 rewrite: plan below. First answer the questions, then build in the order given.
- Before building: test v1.1 on the real bench (Windows). It has only passed a syntax check.

## Parked
- (none)

## Context
- Used at the department (Chalmers IMS), so it should stay reliable and documented, but it is not a product.
- Tags: `v1.0` = original Sept 2025 state; `v1.1` = v1 + vital fixes (GitHub release, legacy). v2 goes on `main`;
  any later v1 fix goes on a `v1` branch cut from the `v1.1` tag.
- Sensor: TE FC22 series, `FC2231` = 0.5–4.5 V amplified output. Range is in the label code `FC2231-0000-XXXX-L`
  (0010/0025/0050/0100 lbf = 44.48/111.21/222.41/444.82 N). Datasheet: span 4.0 V ±0.2 V, zero 0.5 V ±0.05 V,
  accuracy ±1 % span, output ratiometric to the 5 V supply. File: `fc2231-datasheet.pdf`.
- v1 problems v2 must fix: force derived from the datasheet line, never checked against weights; force maths duplicated
  in the sketch and Python (already disagreeing); negatives clamped to 0; Windows-only (`msvcrt`, hard-coded COM5);
  10-bit Uno ADC (~0.054 N per step at 10 lbf, ~0.54 N at 100 lbf); no tests.

## v2 plan
**Done when:** a session with known weights stays within ±1 % of full scale across the range on the department bench.

Questions to settle first:
1. Which range code is on the sensor label?
2. Add an ADS1115 16-bit ADC (~100 kr, ~60x finer than the Uno ADC), or stay on the bare Uno?
3. FC2231 only (OpenScale stays in v1's `archive/`), or keep OpenScale support?
4. Which OS(es) will run it at the department?

Build order:
1. **Firmware:** sketch sends only raw ADC counts (+ optional on-board averaging) and a version/hello line; accepts
   simple commands (rate, info). No force maths on the Arduino.
2. **Python package** (`force_monitor/`): serial reader with port auto-detection (`serial.tools.list_ports`), conversion,
   calibration, CSV writer, terminal UI; cross-platform key handling (no `msvcrt`). Keep the kawaii look.
3. **Calibration:** tare + multi-point known-weight calibration (3–5 weights, least-squares line); report residuals in N and
   % of span; store per sensor (serial/label code, range, date, fit, residuals) in JSON. Warn when calibration is old or missing.
4. **Data:** keep negative values; CSV with raw counts, volts, force, host time + Arduino millis, and a header naming the
   calibration and software version. No temperature column.
5. **Tests without hardware:** fake serial stream (simulated + a recorded real session) driving the reader, calibration and
   CSV code; run in GitHub Actions.
6. **Docs:** README for v2 (setup, calibration procedure with photos of the bench if possible); drop `archive/` from `main`
   (it lives on in v1.x tags).
7. **Acceptance run** on the bench with known weights; record the result in the README.
