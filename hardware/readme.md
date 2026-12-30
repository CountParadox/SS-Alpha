# Hardware

KiCad 10 project. Open `esp-audio.kicad_pro`.

| Path | Contents |
| --- | --- |
| `esp-audio.kicad_*` | Schematic, 2-layer PCB (73.7 x 43.2 mm) and project |
| `lib/` | Custom symbols, footprints and 3D models |
| `production/` | BOM with LCSC part numbers, and placement file |
| [`../docs/schematic.pdf`](../docs/schematic.pdf) | Schematic as a PDF |
| [`../docs/datasheets/`](../docs/datasheets) | Datasheets for the main parts |

The PDF, the render and the `production/` files date from March 2026. They predate the
mono-mix header (J7) added in May 2026, so re-export them before ordering boards.

> [!WARNING]
> **Do not order boards from the current layout.** The ground pour was not refilled after J7
> was added, so it overlaps the audio outputs and 3V3. Once refilled, C17 loses its ground
> connection. Both will be fixed in the next revision.

## Main parts

| Ref | Part | Role |
| --- | --- | --- |
| U2 | ESP32-S3-WROOM-1U-N8R8 | MCU, 8 MB flash, 8 MB octal PSRAM, U.FL antenna |
| U1 | W5500 | SPI Ethernet controller |
| J2 | HR911105A | RJ45 with magnetics |
| U3 | PCM5102A | I2S stereo DAC |
| U10 | MT2492 | 5 V to 3.3 V buck converter |
| J3 | USB-C | Power, flashing and serial console |

## Connectors and buttons

| Ref | Function | Pins |
| --- | --- | --- |
| J1 | 3.5 mm stereo output | Tip left, ring right, sleeve GND |
| J4 | Screw terminal output | 1 left, 2 right, 3 GND |
| J5 | Expansion header | 1 IO37, 2 IO38, 3 IO39, 4 IO40, 5 IO41, 6 IO42, 7 RX, 8 TX, 9 IO2, 10 IO1, 11 3V3, 12 GND |
| J6 | 5 V power | 1 5 V (fused), 2 GND |
| J7 | Mono mix | Jumper joins left and right |
| SW1 | BOOT | Hold while resetting to enter download mode |
| SW2 | RESET | |

IO37 on J5 is not usable: the module's octal PSRAM occupies GPIO35 to GPIO37.

## Design references

- [WIZnet W5500 EVB](https://docs.wiznet.io/pdf-viewer?file=%2Fimg%2Fproducts%2Fw5500%2Fw5500_evb%2Fw5500_evb_v1.0_140527.pdf)
- [Adafruit PCM5102](https://learn.adafruit.com/assets/135547)
- [LilyGO T-ETH-Lite-ESP32S3](https://github.com/Xinyuan-LilyGO/LilyGO-T-ETH-Series/blob/master/schematic/T-ETH-Lite-ESP32S3.pdf)
- [Waveshare ESP32-S3-ETH](https://files.waveshare.com/wiki/ESP32-S3-ETH/ESP32-S3-ETH-Schematic.pdf)
