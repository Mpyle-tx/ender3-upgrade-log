# Ender 3 Upgrade Log

Running log of the upgrades on my Creality Ender 3. I add an entry each time something new goes on the printer.

## Current setup

- Klipper on a BIGTREETECH Manta E3EZ + CB2
- BIGTREETECH TFT35 E3 V3.0 color touchscreen
- Sprite Extruder Pro direct drive
- Dual Z lead screws
- CR Touch auto bed leveling with Klipper bed mesh
- Raspberry Pi camera in Fluidd
- ADXL345 input shaping
- X/Y linear rails, belt tensioners, textured PEI bed
- LED light bars in the frame channels

## Timeline

![Build timeline](docs/figures/timeline.svg)

| Date | Upgrade |
|---|---|
| 2020-08 | [Replacement hotend](upgrades/01-2020-08-replacement-hotend.md) |
| 2020-10 | [Dual-gear Bowden extruder](upgrades/02-2020-10-dual-gear-bowden-extruder.md) |
| 2021-01 | [Creality 4.2.7 silent mainboard](upgrades/03-2021-01-creality-4-2-7-silent-mainboard.md) |
| 2021-05 | [SKR Mini E3 V2.0 + TFT35 color touchscreen](upgrades/04-2021-05-skr-mini-e3-v2-tft35.md) |
| 2022-12 | [Dual Z axis](upgrades/05-2022-12-dual-z-axis.md) |
| 2023-06 | [Sprite Extruder Pro (direct drive)](upgrades/06-2023-06-sprite-extruder.md) |
| 2024-03 | [Manta E3EZ + CB1 + Klipper](upgrades/07-2024-03-manta-cb1-klipper.md) |
| 2024-12 | [CR Touch auto bed leveling](upgrades/08-2024-12-cr-touch-auto-bed-leveling.md) |
| 2025-04 | [CB2 upgrade + Pi camera](upgrades/09-2025-04-cb2-camera.md) |
| 2025-04 | [ADXL345 input shaping](upgrades/10-2025-04-adxl345-input-shaping.md) |
| 2025-09 | [Linear rails, tensioners, and bed](upgrades/11-2025-09-rails-tensioners-bed.md) |
| 2025-09 | [LED light bars](upgrades/12-2025-09-led-light-bars.md) |

## Staged upgrade guide

![Recommended upgrade order](docs/figures/upgrade-order.svg)

Looking back, this is the order I'd recommend for anyone doing the same build — motion system first, toolhead, electronics, finishing touches, and tuning last. Start with the [guide overview](docs/guide/README.md) for warnings, equipment, and key terms.

1. [Motion system](docs/guide/stage-1-motion.md)
2. [Toolhead](docs/guide/stage-2-toolhead.md)
3. [Electronics (the brains)](docs/guide/stage-3-electronics.md)
4. [Finishing touches](docs/guide/stage-4-finishing.md)
5. [Tuning](docs/guide/stage-5-tuning.md)

See also [troubleshooting](docs/guide/troubleshooting.md) and [works cited](SOURCES.md).

## Electronics

![Electronics diagram](docs/figures/electronics.svg)

## Klipper config

[`config/printer-upgrades.cfg`](config/printer-upgrades.cfg) holds the sections added on top of Klipper's Manta E3EZ sample config; [`config/macros.cfg`](config/macros.cfg) holds helper macros. Lines marked `# FROM SAMPLE` take their pin names from the sample file.

## Author

Michael Pyle — [@Mpyle-tx](https://github.com/Mpyle-tx)
