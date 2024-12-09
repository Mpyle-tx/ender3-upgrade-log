# CR Touch auto bed leveling

**2024-12**

Added the official Creality CR Touch probe beside the Sprite hotend, and set up Klipper's bed mesh.

- **Config:** `[bltouch]`, `[safe_z_home]`, and `[bed_mesh]` added; Z now homes with the probe instead of the endstop switch.
- **Z offset:** `PROBE_CALIBRATE`, then `SAVE_CONFIG`.
- **Bed map:** `BED_MESH_CALIBRATE` (or the `MESH_BED` macro), then open the **Heightmap** page in Fluidd to see the bed's surface as a color map.
- **Pin test:** `BLTOUCH_DEBUG COMMAND=pin_down` / `pin_up`.

![Electronics diagram with CR Touch](../docs/figures/electronics.svg)
