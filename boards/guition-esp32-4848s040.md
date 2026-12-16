# Guition ESP32-4848S040

A 4" square touch display with the computer built in. FairSeas uses it for all its display designs.

| | |
|---|---|
| Processor | ESP32-S3 with Wi-Fi |
| Screen | 480x480 pixels, ST7701 controller. Backlight on GPIO 38 |
| Touch | GT911 on I2C: SDA GPIO 19, SCL GPIO 45, address 0x5D (some boards 0x14). Interrupt and reset pins are not used |
| Flash and memory | 16 MB flash, PSRAM |
| Power | 5 V |
| NMEA 2000 | Not built in. Needs a CAN transceiver, or get the data over Wi-Fi |

## Arduino settings that work

| Setting | Value |
|---|---|
| Board | ESP32S3 Dev Module (ESP32 Arduino core 3.x) |
| Flash size | 16MB |
| Partition scheme | 16M Flash (3MB APP / 9.9MB FATFS) |
| PSRAM | OPI PSRAM |
| USB CDC On Boot | Disabled |

With *GFX Library for Arduino*, start from its device definition `ESP32_4848S040_86BOX_GUITION`. It has the pins and timing
for the screen, but not for the touch panel.

## Lessons learned

- **Draw off-screen.** Draw to a canvas in PSRAM, then copy only the strips that changed. Copying the whole picture in
  one go makes the lines jitter.
- **Saving settings can shift the picture.** Writing to flash interrupts the screen. Rebuilding the panel driver after a
  save brings it back.
- **Steadier picture.** FairSeas runs the panel at 8 MHz with a bounce buffer of 20 lines (`480 * 20`), instead of the
  12 MHz and no buffer in the definition.
- **Own types go in a header.** Arduino adds function declarations at the top of the sketch, before your own `struct`
  types. Put the types in a separate `.h` file, or you get "does not name a type".
- **Memory is shared.** Large screen buffers in internal memory can stop Wi-Fi and HTTPS from working.
- **USB cable:** if the computer doesn't see the display, try another cable first. Some only carry power.

Working code: [FairSeas displays](https://github.com/FairSeas/FairSeas/tree/main/displays).
