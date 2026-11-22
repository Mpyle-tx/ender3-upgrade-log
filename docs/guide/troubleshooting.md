# Common Trouble Spots

Most problems during these upgrades have simple fixes.

| Problem | Solution |
|---|---|
| The carriage binds or feels rough after the rails go on | Loosen the rail bolts, slide the carriage end to end, and retighten the bolts one at a time so the rail settles straight. |
| One side of the X gantry sits lower than the other | Turn off the motors and slip the sync belt off one lead screw. Turn that screw by hand until both sides measure the same height, put the belt back on, and home the printer again. |
| The first layer is too high or too smashed after adding the CR Touch | Run `PROBE_CALIBRATE` to reset the probe's Z offset, then run `SAVE_CONFIG`. |
| TPU tangles or jams in the extruder | Print TPU at about half the normal speed and keep retraction short, so the soft filament does not bunch up inside the extruder. |
| Klipper reports that it cannot connect to the mainboard | Check the serial path under `[mcu]` in `printer.cfg` (`ls /dev/serial/by-id/*`), and flash Klipper to the Manta again if needed. |
| Klipper shows an "ADC out of range" error and will not heat | A temperature sensor is reading wrong. Turn off the power, check that the hotend and bed thermistor plugs are seated in the correct ports, and look for broken wires. |
| A motor moves the wrong way when homing | Press **Emergency Stop**. In `printer.cfg`, add or remove the `!` in front of that motor's `dir_pin`, then restart Klipper. |
| The CR Touch does not drop its pin or reports an error | Check the probe cable and the `sensor_pin` and `control_pin` lines under `[bltouch]`. Run `BLTOUCH_DEBUG COMMAND=pin_down` to test the pin by itself. |
| Ringing remains after input shaping | Tighten the belts with the X and Y tensioners, tighten any loose frame bolts, then run `SHAPER_CALIBRATE` again. |
