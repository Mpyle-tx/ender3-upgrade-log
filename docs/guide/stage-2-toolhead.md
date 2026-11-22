# Stage 2: Upgrade the Toolhead

With a solid, level frame in place, upgrade the parts that melt and place the plastic.

## 4. Install the Sprite direct-drive extruder and hotend

The stock Ender 3 uses a Bowden setup, where the extruder motor sits on the frame and pushes filament through a long tube ("Creality Ender 3 Review"). Soft filaments like TPU bend and jam inside that tube. The Sprite mounts the extruder directly above the hotend, so the filament path is short and controlled.

- Its dual-gear drive grips the filament from both sides and pushes with up to 80 N of force.
- Its all-metal hotend reaches 300°C for high-temperature materials, and Creality lists TPU among its supported filaments along with PLA, ABS, PA, and PC ("Official CREALITY").
- This is what makes flexible and specialty materials practical.
- **Check:** heat the hotend and push a few centimeters of filament through by hand. It should come out of the nozzle in a smooth, steady line.

## 5. Mount the CR Touch probe

Once the Sprite is in place, add the CR Touch. It taps the bed at a grid of points and builds a map of its surface. The printer then adjusts the nozzle height as it prints, which replaces sliding a sheet of paper under the nozzle at each corner.

- Install the probe after the hotend, because its position is measured from the nozzle.
- In Klipper, enter those offsets under `[bltouch]` and run `BED_MESH_CALIBRATE` to create the bed map.
- **Check:** open the **Heightmap** page in Fluidd, which shows the bed's surface as a color map.

Klipper commands used with the probe:

```
BLTOUCH_DEBUG COMMAND=pin_down   ; test the pin by itself
BLTOUCH_DEBUG COMMAND=pin_up
PROBE_CALIBRATE                  ; set the Z offset
SAVE_CONFIG
BED_MESH_CALIBRATE               ; build the bed map
```
