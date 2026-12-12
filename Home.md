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
- **[Notifications](Configuration#notifications)** - full-screen messages from
  Home Assistant: the action, its four fields, the 22 icons and the time slider.
- **[Shopping list](Configuration#shopping-list)** - a to-do list as a carousel
  screen, and the one Home Assistant setting it needs.
- **[Calendar](Configuration#calendar)** - the next few days from one or more
  calendars as a carousel screen, and which calendars are too verbose for it.
- **[Action tiles](Configuration#action-tiles)** - up to six buttons that run
  something in Home Assistant, how a tap picks its action, and the
  [home status line](Configuration#home-status-line).
- **[Stop word](Configuration#stop-word)** - "Stop" with no wake word, to
  silence an alarm or cut a reply short.
- **[Night mode](Configuration#night-mode)** - dimming on a schedule, and what
  brings the screen back up.
- **[Media screen](Configuration#media-screen)** - the player one swipe sideways
  from home: cover art, progress bar, and why a dim next button is usually the
  player telling the truth rather than a fault.

## In the repository

- [docs/HARDWARE.md](https://github.com/MichalZaniewicz/esphome-esp32-s3-box-3-va/blob/main/docs/HARDWARE.md)
  - pinout, I2C map and the traps this board sets.
- [base/faces/README.md](https://github.com/MichalZaniewicz/esphome-esp32-s3-box-3-va/blob/main/base/faces/README.md)
  - the characters, and how to draw your own.
- [base/lang/README.md](https://github.com/MichalZaniewicz/esphome-esp32-s3-box-3-va/blob/main/base/lang/README.md)
  - translations.
- [CHANGELOG.md](https://github.com/MichalZaniewicz/esphome-esp32-s3-box-3-va/blob/main/CHANGELOG.md)
  - what changed in each release (current: **v1.4.0**) and, more usefully, why.
