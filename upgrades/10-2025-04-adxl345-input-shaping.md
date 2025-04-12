# ADXL345 input shaping

**2025-04**

Mounted a BIGTREETECH ADXL345 accelerometer and tuned Klipper's input shaping to cancel ringing.

- **X axis:** accelerometer on the toolhead. **Y axis:** accelerometer on the bed (the bed is what moves in Y on an Ender 3).
- `ACCELEROMETER_QUERY` to confirm the sensor, then `SHAPER_CALIBRATE AXIS=X` and `AXIS=Y` (or the `SHAPE_X` / `SHAPE_Y` macros), then `SAVE_CONFIG`.
- **Verify:** ringing test tower before and after.

![Electronics diagram with ADXL345](../docs/figures/electronics.svg)
