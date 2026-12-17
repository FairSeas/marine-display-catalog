# Waveshare ESP32-S3-Touch-LCD-4

A 4" square touch display with the computer built in, like the [Guition](guition-esp32-4848s040.md), plus a CAN connection
and a wide power input.

> **Not tested by FairSeas.** We don't have this display. The facts below come from
> [Waveshare's documentation](https://docs.waveshare.com/ESP32-S3-Touch-LCD-4) and
> [example code](https://github.com/waveshareteam/ESP32-S3-Touch-LCD-4). A test screen with these pins builds without
> errors, but has not been run on the display. If you try it, please tell us how it went.

| | |
|---|---|
| Processor | ESP32-S3 with Wi-Fi |
| Screen | 480x480 pixels, ST7701 controller |
| Touch | GT911 on I2C: SDA GPIO 15, SCL GPIO 7. The **ESP32-S3-LCD-4** without "Touch" has no touch panel |
| Flash and memory | 16 MB flash, 8 MB PSRAM |
| Power | USB-C or the screw terminal. Waveshare gives 7 to 36 V on the product page, so check yours |
| NMEA 2000 | CAN transceiver built in: TX GPIO 6, RX GPIO 0. Read [the warning](#before-you-connect-it-to-nmea-2000) first |

## Check the hardware version first

A small helper chip switches the backlight and resets the screen and touch panel. It is not the same in every version, and
with the wrong code the screen stays black.

| Version | Helper chip | Helper chip on I2C |
|---|---|---|
| V4 | CH32V003 at address 0x24 | SDA GPIO 15, SCL GPIO 7 |
| V2, V3 | TCA9554, according to the older documentation | SDA GPIO 15, SCL GPIO 7 |
| V1 | TCA9554 | SDA GPIO 8, SCL GPIO 9 |

To turn on the screen on V4, write to the helper chip in this order: register 0x02 = 0xFF, register 0x03 = 0x00, wait 200 ms,
register 0x03 = 0x2A, wait 200 ms. For older versions, use Waveshare's examples for that version.

## Arduino settings

| Setting | Value |
|---|---|
| Board | ESP32S3 Dev Module (ESP32 Arduino core 3.x) |
| Flash size | 16MB |
| Partition scheme | 16M Flash (3MB APP / 9.9MB FATFS) |
| PSRAM | OPI PSRAM |
| USB CDC On Boot | Enabled |

The tools and libraries are the same as for the [Guition](guition-esp32-4848s040.md#what-you-need), except that it normally
needs no USB driver.

## Screen pins

*GFX Library for Arduino* 1.6.9 has no ready-made definition for this display. Waveshare's examples use these:

| Signal | GPIO |
|---|---|
| CS, SCK, MOSI | 42, 2, 1 |
| DE, VSYNC, HSYNC, PCLK | 40, 39, 38, 41 |
| R0 to R4 | 46, 3, 8, 18, 17 |
| G0 to G5 | 14, 13, 12, 11, 10, 9 |
| B0 to B4 | 5, 45, 48, 47, 21 |

Start sequence `st7701_type1_init_operations`, rotation 2. Horizontal and vertical timing are the same as for the Guition.

## Before you connect it to NMEA 2000

- **Use listen-only mode.** Waveshare's CAN examples send messages, and the receive example sends every message back. Do not
  use them on a boat network.
- **Set the speed to 250 kbit/s.** The examples use 500.
- **Keep the 120 ohm switch for CAN off.** The boat's network has its own terminators.
- Or leave the CAN connection alone and get the data over Wi-Fi. That is the safest choice.

The [lessons learned](guition-esp32-4848s040.md#lessons-learned) about drawing, memory and protection should apply here too.
