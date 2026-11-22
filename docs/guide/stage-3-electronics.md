# Stage 3: Install the Brains

Replace the electronics only after the hardware is finished. That way the new board is set up once for every upgrade, not reconfigured after each one.

## 6. BIGTREETECH Manta E3EZ + CB2 + Klipper

The stock Ender 3 runs on an 8-bit board. The Manta E3EZ is a 32-bit board with five driver slots — enough for X, Y, both Z motors, and the extruder. The CB2 compute module plugs directly into the Manta and runs Klipper's host software. Klipper moves the heavy motion math off the mainboard onto the CB2, allowing faster and more precise printing. The CB2 also connects to Wi-Fi, so the printer can be controlled from any browser through Fluidd.

### Setup in four parts

1. **Prepare the CB2.** Write the OS image to the CB2, set the Wi-Fi name and password, and install Klipper, Moonraker, and Fluidd.
2. **Open Fluidd** in a web browser at the printer's network address.
3. **Flash the Manta.** Build the Klipper firmware for the Manta, copy it to a microSD card as `firmware.bin`, and power on the board to flash it.
   ```bash
   cd ~/klipper
   make menuconfig     # choose the MCU settings listed for the Manta E3EZ in BTT's docs
   make clean && make
   # copy out/klipper.bin to the SD card, renamed to firmware.bin
   ```
4. **Build `printer.cfg`.** Start from Klipper's sample file for the Manta E3EZ and add every upgrade from Stages 1 and 2 — see [`../../config/printer-upgrades.cfg`](../../config/printer-upgrades.cfg).

![Electronics diagram](../figures/electronics.svg)

![Manta E3EZ driver assignments](../figures/manta-drivers.svg)

**Check:** Fluidd shows the printer as **Ready** and each axis homes in the correct direction.

## 7. Color LCD

With the board running, add the color screen for control at the printer without a computer. It can run a standard Marlin-style interface or a Klipper interface.

## 8. Printed electronics case and lid

A case and lid sized for the Manta and CB2 protect the board and keep wiring neat. This is the first part the upgraded printer makes for itself. Mount the board inside, then route and bundle the wires with zip ties.
