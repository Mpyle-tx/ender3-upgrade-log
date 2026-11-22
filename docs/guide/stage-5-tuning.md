# Stage 5: Tune It All Together

Every printer shakes at certain speeds, leaving faint ripples called **ringing** on prints. Klipper's input shaping measures those vibrations and cancels them. Tune last, because every hardware change — even the TPU feet — changes how the printer vibrates.

## 12. Mount the ADXL345 and run SHAPER_CALIBRATE

On the Ender 3 the hotend moves along X and the bed moves along Y, so:

- Test **X** with the accelerometer on the **toolhead**.
- Test **Y** with the accelerometer on the **bed**.

```
ACCELEROMETER_QUERY          ; confirm the sensor responds
SHAPER_CALIBRATE AXIS=X      ; accelerometer on toolhead
SHAPER_CALIBRATE AXIS=Y      ; accelerometer on bed
```

`SHAPER_CALIBRATE` shakes each axis through a range of speeds and records the results.

## 13. Save the results

Klipper reports the recommended shaper type and frequency for each axis.

```
SAVE_CONFIG
```

The printer restarts with input shaping on.

### Verify

Print a ringing test tower before and after. With input shaping on, ripples next to sharp corners should be faint or gone.

### Graph the results (optional)

```bash
~/klipper/scripts/calibrate_shaper.py /tmp/calibration_data_x_*.csv -o /tmp/shaper_x.png
~/klipper/scripts/calibrate_shaper.py /tmp/calibration_data_y_*.csv -o /tmp/shaper_y.png
```

Each graph shows the axis's vibration peaks and the recommended shaper.
