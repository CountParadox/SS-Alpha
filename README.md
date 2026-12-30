# SS-Alpha

An open-source wired network audio receiver. Plug in Ethernet and USB-C, connect the line
output to an amp or powered speakers, and stream to it from Music Assistant, AirPlay or
Lyrion Music Server.

![SS-Alpha board render](docs/images/assembly.png)

- **Wired first:** W5500 Ethernet with an RJ45 jack. The module also has Wi-Fi, through a U.FL antenna.
- **Line-level stereo:** PCM5102A DAC to a 3.5 mm jack and a screw terminal, with a jumper for mono.
- **Room to run:** ESP32-S3 with 8 MB flash and 8 MB PSRAM.
- **Three firmware options**, all with the same pinout. Switch by reflashing over USB-C.

```mermaid
flowchart LR
    NET[Ethernet] --> W5500 -->|SPI| ESP[ESP32-S3]
    ESP -->|I2S| DAC[PCM5102A] --> OUT[3.5 mm jack<br/>screw terminal]
    USB[USB-C 5 V] --> BUCK[3.3 V buck] --> ESP
```

## Choose a firmware

| | [Sendspin (ESPHome)](esphome/ss-alpha-sendspin-ethernet.yaml) | [AirPlay 2](https://github.com/CountParadox/airplay-esp32-ss-alpha) | [Squeezelite](https://github.com/CountParadox/squeezelite-esp32-ss-alpha) |
| --- | --- | --- | --- |
| **Best for** | Music Assistant and Home Assistant | iPhone, iPad and Mac | Lyrion Music Server (LMS) |
| **Plays from** | Sendspin, plus HTTP media and announcements from Home Assistant | AirPlay 2 | LMS, AirPlay 1, Spotify Connect* |
| **Network** | Ethernet | Ethernet, Wi-Fi as fallback | Ethernet or Wi-Fi |
| **Set up with** | Home Assistant or YAML | Web page | Web page |
| **Status LED on GPIO38** | Yes | Yes | No |
| **Based on** | [ESPHome](https://esphome.io) | [rbouteiller/airplay-esp32](https://github.com/rbouteiller/airplay-esp32) | [sle118/squeezelite-esp32](https://github.com/sle118/squeezelite-esp32) |

\* Spotify Connect needs your own Spotify client ID and secret compiled in.

Not sure? Start with **Sendspin** if you run Home Assistant, or **AirPlay 2** if you mostly
play from Apple devices.

## Flash it

Each firmware is a single `*-factory.bin` image, written to address `0x0`.

1. Connect the board over USB-C. If no serial port appears, hold **BOOT**, tap **RESET**, then release **BOOT**.
2. Install esptool with `pip install esptool`.
3. Erase the chip when changing from one firmware to another, then write the image:

   ```bash
   esptool --chip esp32s3 erase-flash
   esptool --chip esp32s3 write-flash 0x0 ss-alpha-sendspin-factory.bin
   ```

4. Tap **RESET**.

## Build it

**Sendspin** needs ESPHome 2026.12 or newer:

```bash
esphome run esphome/ss-alpha-sendspin-ethernet.yaml
```

Each board adds the end of its MAC address to its name, so one config works for several boards.

**AirPlay 2** needs ESP-IDF 6.1, from a clone of the fork:

```bash
idf.py -DIDF_TARGET=esp32s3 -DSDKCONFIG_DEFAULTS="config/sdkconfig.defaults;config/sdkconfig.defaults.ss-alpha" build
```

**Squeezelite** needs ESP-IDF 4.4.8, from a clone of the fork with submodules:

```bash
pip install "protobuf<5" "grpcio-tools==1.62.3" "setuptools<80"
cp build-scripts/SS-Alpha-sdkconfig.defaults sdkconfig
idf.py -DSDKCONFIG_DEFAULTS=build-scripts/SS-Alpha-sdkconfig.defaults -DDEPTH=16 build
```

## Pinout

| Function | GPIO | | Function | GPIO |
| --- | :-: | --- | --- | :-: |
| I2S bit clock (BCK) | 18 | | Ethernet SCLK | 12 |
| I2S word select (LRCK) | 16 | | Ethernet MOSI | 11 |
| I2S data (DIN) | 17 | | Ethernet MISO | 13 |
| WS2812 status LED | 38 | | Ethernet CS | 10 |
| USB D- / D+ | 19 / 20 | | Ethernet INT | 9 |
| BOOT button | 0 | | Ethernet RST | 14 |

The DAC needs no master clock. The latest layout has a WS2812B status LED (D8) at the board edge
between the USB-C and Ethernet jacks. Boards made before it have none: wire one to header J5
(pin 2 data, pin 11 3V3, pin 12 GND).

## Repository layout

| Folder | Contents |
| --- | --- |
| [`esphome/`](esphome) | Sendspin firmware config |
| [`hardware/`](hardware/readme.md) | KiCad project, BOM and connector pinouts |
| [`docs/`](docs) | Schematic PDF, datasheets and images |

## Planned

- Power over Ethernet

## License

[GPL-3.0](LICENSE). The AirPlay and Squeezelite forks carry their own licenses.
