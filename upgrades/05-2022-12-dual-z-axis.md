# Dual Z axis

**2022-12**

Added the BIGTREETECH dual Z axis kit: a second Z stepper motor and lead screw on the right side, so both ends of the X gantry are driven instead of just one.

- **Why:** a single Z screw lets the far end of the gantry sag or lag, which throws off the first layer.
- **Wiring:** the SKR Mini E3 V2.0 has one Z driver, so both Z motors share it.
- **Check:** both ends of the gantry measure the same height above the bed.
- **Update 2024-03:** each Z motor now has its own driver slot on the Manta E3EZ ([2024-03](07-2024-03-manta-cb1-klipper.md)).
