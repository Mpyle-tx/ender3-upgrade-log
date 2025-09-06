# Linear rails, tensioners, and bed

**2025-09**

A round of motion-system and bed upgrades:

| Part | What it does |
|---|---|
| Creality X-axis MGN12C linear rail kit (Sprite-compatible mount) | Replaces the V-wheels on X with a steel rail |
| Y-axis MGN12H 300 mm linear rail kit | Replaces the V-wheels under the bed |
| BZ 3D belt tensioners (2020 X / 4020 Y) | Belt tension set with a thumb screw |
| Double-sided textured PEI sheet, 235×235 mm | Magnetic, flexible print surface |
| Bed insulation foam, 220×220×5 mm | Under the heated bed for faster, steadier heating |
| Hardened steel MK8 nozzle set, 0.2–1.0 mm | Abrasive filaments and different line widths |
| X/Y/Z stepper and endstop cables | Replacement wiring |

- **Rail check:** the carriage slides end to end with no binding. If it binds, loosen the rail bolts, slide the carriage end to end, and retighten one at a time.
- **Note:** rails and tensioners change how the printer vibrates, so input shaping should be re-run after this upgrade (`SHAPE_X`, `SHAPE_Y`, `SAVE_CONFIG`).
