# Manta E3EZ + CB1 + Klipper

**2024-03**

Replaced the SKR Mini E3 V2.0 with a BIGTREETECH Manta E3EZ V1.0 (five EZ2209 driver slots) and a CB1 compute module, and switched from Marlin to Klipper.

- **Drivers:** X, Y, Z, Z1 (second Z motor on its own slot), and the extruder.
- **CB1:** plugs into the Manta and runs Klipper's host software, Moonraker, and the Fluidd web interface over Wi-Fi.
- **Config:** [`config/printer-upgrades.cfg`](../config/printer-upgrades.cfg), on top of Klipper's Manta E3EZ sample config.

## Setup

1. Write the CB1 OS image, set the Wi-Fi name and password, and install Klipper, Moonraker, and Fluidd.
2. Open Fluidd in a browser at the printer's network address.
3. Build Klipper firmware for the Manta, copy it to a microSD card as `firmware.bin`, and power on the board to flash it.
4. Start `printer.cfg` from Klipper's Manta E3EZ sample and add the dual Z and Sprite sections.

**Check:** Fluidd shows the printer as **Ready** and each axis homes in the correct direction.

## Color screen

Reconnected the TFT35 color touchscreen to the Manta, so the printer can still be run from the screen without a computer.

## Electronics case

Printed a new case and lid sized for the Manta and CB1, mounted the board inside, and bundled the wiring with zip ties.

## Diagrams

![Electronics diagram](../docs/figures/electronics.svg)

![Manta E3EZ driver assignments](../docs/figures/manta-drivers.svg)
- **Update 2025-04:** CB1 replaced by a CB2 ([2025-04](09-2025-04-cb2-camera.md)).
