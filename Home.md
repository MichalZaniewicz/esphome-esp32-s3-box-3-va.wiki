# ESPHome voice assistant for the ESP32-S3-BOX-3

A Home Assistant voice satellite built on LVGL and the GT911 touchscreen, with a
swappable animated character on screen.

Start at the
[README](https://github.com/MichalZaniewicz/esphome-esp32-s3-box-3-va): what it
does, how to flash it, and the few settings worth choosing up front.

## Pages here

- **[Configuration](Configuration)** - every substitution, grouped by topic:
  audio routing, wake word tuning, screens, sounds, fonts, boot animation.
- **[TTS routing](TTS-routing)** - where a spoken reply comes out, and why the
  `External player` option starts a local playback only to cancel it.

## In the repository

- [docs/HARDWARE.md](https://github.com/MichalZaniewicz/esphome-esp32-s3-box-3-va/blob/main/docs/HARDWARE.md)
  - pinout, I2C map and the traps this board sets.
- [base/faces/README.md](https://github.com/MichalZaniewicz/esphome-esp32-s3-box-3-va/blob/main/base/faces/README.md)
  - the characters, and how to draw your own.
- [base/lang/README.md](https://github.com/MichalZaniewicz/esphome-esp32-s3-box-3-va/blob/main/base/lang/README.md)
  - translations.
- [CHANGELOG.md](https://github.com/MichalZaniewicz/esphome-esp32-s3-box-3-va/blob/main/CHANGELOG.md)
  - what changed and, more usefully, why.
