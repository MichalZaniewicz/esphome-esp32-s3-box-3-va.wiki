# Configuration reference

Every setting below is a substitution you can put in your own thin config, which
always outranks the packages. Nothing here is required: the defaults are the ones
the core ships with, and most people change four or five of them.

The [README](https://github.com/MichalZaniewicz/esphome-esp32-s3-box-3-va#configuration)
covers the handful worth setting before the first flash. This is the rest.

Day-to-day settings are not here at all, because they are Home Assistant
entities rather than config: microphone mute, mic gain, wake sound, screen
brightness, TTS output, wake word engine location, the Stop word and the
timer switch.

## Identity and network

There is no timezone setting, on purpose. ESPHome's Home Assistant time platform
defines `USE_HOMEASSISTANT_TIMEZONE` only when a `timezone:` option is **absent**,
and then takes the zone from Home Assistant along with the time. Setting one
would switch that off and pin the device to whatever was compiled in, so the core
leaves it out and the clock follows Home Assistant wherever it moves.


| Substitution | Default | What it does |
|---|---|---|
| `name` | `esp32-s3-box-3-va` | Device name. Changing it re-creates every entity in Home Assistant, orphaning the old ones. |
| `friendly_name` | `S3 Box 3 Voice` | Display name in Home Assistant. Safe to change. |
| `hidden_ssid` | `false` | `true` enables `fast_connect`, required for a hidden SSID. |

## Audio and TTS routing

The options themselves, and why they are shaped this way, are on
[TTS routing](TTS-routing).

| Substitution | Default | What it does |
|---|---|---|
| `external_media_player_id` | `media_player.none` | The speaker this room has besides the box. Which player the `External player` and `Both` options talk to, and what the media screen watches unless told otherwise. The default is deliberately not a real entity: it means there is no such speaker, so replies stay on the box and nothing needs setting. It is spelled like an entity because the components reading it reject anything without exactly one dot. |
| `tts_output_default` | `This device` | Boot default of the `TTS output` select: `This device`, `External player` or `Both`. Spoken replies only; the timer alarm always rings on the box. Leave it here when there is no external speaker - the other two options then do nothing, since there is nothing to call. |
| `volume_min` / `volume_max` | `0.5` / `0.8` | Media player clamps for the onboard speaker. |
| `tts_hold_base_ms` | `700` | How long the replying phase is held past the pipeline, plus the per-character figure below. |
| `tts_hold_ms_per_char` | `70` | Milliseconds of hold per character of the reply. Only used when TTS plays on an external speaker: the box hands over a URL and never hears the result. It is no longer the primary mechanism - the box follows the player's own state in Home Assistant and this estimate is the deadline and the fallback for a player that reports nothing useful. Raise it if the animation finishes early. |
| `tts_hold_lead_ms` | `1200` | Added to the estimate for the second or so a cast speaker spends buffering before it makes a sound, while the box is already animating. |
| `tts_hold_max_ms` | `60000` | Cap, so a runaway estimate cannot hold the device. |
| `tts_wait_start_ms` | `4000` | How long to wait for the external player to say `playing` before giving up on its state and waiting out the estimate instead. |

## Microphone

Input sensitivity is a live Home Assistant `number`, **Mic gain**, 0 to 36 dB in
3 dB steps, restored across reboots. This is the hardware gain on the ES7210 ADC
and it sits *before* the split, so it moves the raw stream feeding **both** the
wake word and the Home Assistant speech-to-text. Lower it if the microphone picks
up too much of the room; if the wake word then needs shouting at, raise
`mww_gain_factor` (below) rather than putting mic gain back, since that lifts the
wake word alone without making speech-to-text hear more. Note that 0 dB is unity
gain, not silence: a nearby voice still crosses the wake word threshold there,
helped by the separate `mww_gain_factor` multiplier.

| Substitution | Default | What it does |
|---|---|---|
| `mic_gain_default` | `12` | Boot default and pre-restore value of the **Mic gain** number, in dB. The ES7210 chip's own default is 24; this repo ships 12 instead, measured to cut false wake-ups roughly threefold in a lived-in kitchen with no cost to detection. The live number overrides this once its saved value is restored. Valid ES7210 steps: 0, 3, 6, 9, 12, 15, 18, 21, 24, 27, 30, 33, 34.5, 36, 37.5. |

## Sounds

| Substitution | Default | What it does |
|---|---|---|
| `wake_sound_file` | repo `wake.wav` | The beep when the wake word fires, toggled in Home Assistant by the `Wake sound` switch. 180 ms, generated for this repo rather than borrowed from Voice PE's longer one. |
| `boot_sound_file` | repo `boot.mp3` | A 3.5 s chime (the Waveshare satellite's own), played once when the box is first ready after a boot. Toggled by the `Boot sound` switch, and skipped while night mode has the screen dimmed. Not played when only Home Assistant restarts. |
| `timer_finished_sound_file` | repo `timer_finished.flac` | The timer alarm. Compiled into flash, so it rings without network, and always on the box's own speaker. Any URL or local MP3/FLAC/WAV. |

## Full duplex and barge-in

The core runs the microphone and the box's own speaker at the same time,
using the board's hardware echo reference (TDM slot 1) to cancel what the box
hears of itself. Two practical effects, neither one a substitution - both are
just how the firmware behaves now:

- **Say the wake word again while a reply is still playing, and it cuts the
  reply short and starts listening** - on the box's own speaker, or on an
  external one (`TTS output` set to `External player` or `Both`).
- **A ringing timer can be silenced by voice**, not just by touch: the wake
  word is heard immediately, because a ringing timer never stops it the way
  an active conversation does (below).
- **"Stop" on its own stops it**, with no wake word first - see
  [Stop word](#stop-word).

`micro_wake_word` turns itself off the instant a pipeline leaves idle and
only comes back once a reply has fully finished - stock ESPHome behaviour,
not something this repo controls - so the wake word is deliberately
restarted the moment a reply starts (`on_tts_start`) rather than waiting for
it to end. That is also why `alexa_sliding_window` below is `1` rather than
the stock `3`: the one-frame detection peak has to clear the cutoff *while
the box is talking*, and a wider average dilutes it below the threshold.

## Wake word

| Substitution | Default | What it does |
|---|---|---|
| `mww_gain_factor` | `4` | Input gain for the wake word only, 1 to 64. `micro_wake_word` runs on the raw microphone stream and sees none of the gain Home Assistant applies to speech-to-text, so this is a separate knob. |
| `alexa_probability_cutoff` | `0.9` | Detection threshold, and where the `Wake word cutoff` number on the device page starts. Compared against the average over the sliding window, not the peak. Raised from `0.7` in v1.3.1: in a kitchen where people talk, 0.7 measured about six false wake-ups a day and 0.9 three in 54 hours, with every real "Alexa" still answered. A box that already saved its own cutoff keeps it. |
| `alexa_sliding_window` | `1` | Frames averaged - **not the stock 3**, and deliberately different from the other two models below. See [Full duplex and barge-in](#full-duplex-and-barge-in) for why. |
| `okay_nabu_probability_cutoff` | `0.9` | As above, for the second model. |
| `okay_nabu_sliding_window` | `3` | Never part of the barge-in measurement, so it keeps the stock window rather than copying an unvalidated change. |
| `hey_jarvis_probability_cutoff` | `0.9` | As above, for the third model. |
| `hey_jarvis_sliding_window` | `3` | Same reasoning as `okay_nabu_sliding_window`. |

If the wake word starts getting missed, lower `Wake word cutoff` on the device
page before widening the window; it applies at once, no rebuild. If it still
fires at conversation, lower `Wake word gain` (4 by default) before going past
0.9: it quietens the far side of the room more than someone speaking to the
box.

### Stop word

A fourth model, **Stop**, listens only while there is something to stop: a
ringing timer, a reply (on the box, or on the external speaker when `TTS
output` sends it there), or anything else the box itself is playing. Saying
"Stop" then silences the alarm, cuts the reply short and stops playback, all
in one go, and the box goes back to waiting: no wake word first, no beep, no
new conversation. The model and the arrangement are the ones Home Assistant
Voice PE uses.

It is an internal model, so it never appears in Home Assistant's wake word
picker and choosing a wake word there never touches it. While nothing is
playing it is switched off entirely, which costs no inference and frees its
memory; even while it runs, its working memory comes from PSRAM, not the
internal RAM this board is short of. A false "stop" can at worst end a reply
early, never start a conversation.

It needs **Wake word engine location** set to **On device**: with the engine in
Home Assistant the box runs no wake word model of its own. The **Stop word**
switch on the device page turns it off.

| Substitution | Default | What it does |
|---|---|---|
| `stop_probability_cutoff` | `0.5` | Detection threshold, the model's own default (as in Voice PE). |
| `stop_sliding_window` | `5` | Frames averaged, also the model's own default. |

## Screens

| Substitution | Default | What it does |
|---|---|---|
| `idle_page` | `page_status` | Which page shows when nothing is happening. `page_home` for the clock, `page_face` for the character. |
| `idle_page_alt` | `page_status` | The other idle page. Tapping the idle screen swaps between the two, and the choice survives a reboot. Leave them equal to disable the tap. |
| `listening_page`, `thinking_page`, `replying_page`, `error_page`, `muted_page`, `timer_page` | `page_status` | Which page each phase shows. Screen packages claim these; `base/screens/face.yaml` takes them all. |

Boot, no-Wi-Fi and no-Home-Assistant pages are fixed: they have to work before
any optional screen is up.

### Gestures

The idle screen reads two touch gestures, on top of the button under the screen:

- **Tap** swaps between `idle_page` and `idle_page_alt` (see the table above).
- **Swipe** moves you around the idle screen. Home has two vertical neighbours,
  named by substitution, and a horizontal carousel.

**Vertical** is one level deep, does not loop, and belongs to home. Left at their
default a swipe does nothing, so it is opt-in. The shipped example sets
`idle_page_above: page_settings`, so out of the box **one swipe down brings in the
settings screen** - the microphone, wake sound and reply-routing tiles plus a
volume slider; swipe up to send it back.

<img src="https://github.com/MichalZaniewicz/esphome-esp32-s3-box-3-va/raw/main/base/assets/settings.png" width="320" alt="Settings screen, one swipe down from home">

| Substitution | Default | What it does |
|---|---|---|
| `idle_page_above` | `${idle_page}` | Screen revealed by a swipe **down** (it comes in from the top). The shipped config points this at `page_settings`. |
| `idle_page_below` | `${idle_page}` | Screen revealed by a swipe **up**. |
| `swipe_min_px` | `28` | Travel in pixels before a drag counts as a swipe. Tuned down from LVGL's 50, which was dropping deliberate swipes. Raise it if taps get read as swipes; lower it if swipes get missed. |
| `swipe_min_velocity` | `2` | Speed threshold that goes with `swipe_min_px`. |

### Home style

`base/screens/home-styles.yaml` adds a **"Home style"** select to Home Assistant:
40 looks for the home screen - fonts, colours, gradient backgrounds, layouts, a
temperature/humidity dashboard, and an eight-palette "Station" family with a big
outdoor reading over a small indoor strip - switched at runtime with no rebuild,
and the choice is restored after a reboot. It rides on `home.yaml` and touches
nothing else. There is no substitution to set beyond the three captions
(`station_outdoor_label`, `station_indoor_label`, `station_humidity_label`,
overridden by a language package the same way `home_indoor_label` is): install
the package and the select appears. The gallery, rendered at 320x240, is in the
[README](https://github.com/MichalZaniewicz/esphome-esp32-s3-box-3-va#home-styles).

### Switch screens by voice

`base/screens/show-screen.yaml` adds four buttons to Home Assistant - **Show
home screen**, **Show weather screen**, **Show thermostat screen**, **Show
media screen** - each jumping the display straight there. Needs `home.yaml`,
`weather.yaml`, `climate.yaml` and `media.yaml` all installed first, because
unlike `home-styles.yaml` (which only ever touches widgets `home.yaml`
itself declares) this file has to name `page_weather` / `page_climate` /
`page_media` directly, and can only do that by requiring the packages that
declare them.

Pressing a button sets the same `idle_pos` / `idle_page_idx` globals a
horizontal swipe leaves behind, then calls the core's own `show_phase_page`:
immediately if the device is already idle, or the moment the current
conversation ends if it is not. Nothing here interrupts an active
listen/think/reply.

**Four buttons, not one select.** An earlier version was a single "Show
screen" select with four options - simpler to expose, but Home Assistant's
OpenAI Conversation integration kept reaching for the generic `turn_on`
intent instead of `select.select_option`, which a select does not support,
and every call failed (`IntentHandleError` in the log). A button only ever
does one thing - press it - so there is no service name or option value
left for the model to get wrong.

### Draw on screen

`base/screens/canvas.yaml` gives Home Assistant a screen it can draw on -
rectangles, circles, text and Material Design icons on a blank 320x240
page - unreachable any other way (no button, no swipe): nothing on the Box
names it, so only Home Assistant can put it up. Needs nothing else
installed.

**Two entry points, one drawing engine.** A native API service,
`draw_on_screen`, takes the spec as a plain call parameter with no length
limit - it shows up in Home Assistant as `esphome.<name>_draw_on_screen`
(check Developer tools -> Actions, domain `esphome`, once the package is
flashed). A `text` entity, "Draw on screen", runs through the same code for
quick manual testing from the HA UI, capped at Home Assistant's 255
characters per entity state - roughly 8-12 short elements. Through the
service, the real ceiling is the widget pool instead: 30 elements total (16
rect/circle, 8 text, 6 icon), fixed at boot and never reallocated per draw.

The spec is a small pipe-delimited format, not JSON, the same choice
`weather.yaml` and `climate.yaml` already made:

```
rect,X,Y,W,H,RADIUS,RRGGBB
circle,CX,CY,R,RRGGBB
text,X,Y,SIZE,RRGGBB,label text
icon,X,Y,SIZE,RRGGBB,name
```

Elements pipe-separated, fields within one comma-separated. `circle` is
`rect` underneath - centre and radius, converted to a top-left corner and
clamped round by LVGL - so both share one 16-slot pool. SIZE for `text` is
0 (16px), 1 (24px) or 2 (40px); for `icon`, 0 (24px) or anything else
(48px). Colour is six hex digits, no `#`. Icon names, all codepoints
already shipped elsewhere in this repo rather than freshly guessed (a wrong
one draws nothing, it does not fail the build): `sun cloud partly-cloudy
rain pouring snow snow-rain fog hail lightning storm wind wind2 night alert
thermometer humidity fire minus plus`. No diagonal lines - `lv_line` is not
compiled into this build's LVGL at all - a bar chart is rects of different
heights instead, and it does not have to be data at all. "Alexa, draw
something to cheer me up" is just circles and a line of text:

```
circle,160,100,70,FFD700|circle,138,85,9,1B1F27|circle,182,85,9,1B1F27|circle,122,130,5,1B1F27|circle,135,142,5,1B1F27|circle,148,148,5,1B1F27|circle,160,150,5,1B1F27|circle,172,148,5,1B1F27|circle,185,142,5,1B1F27|circle,198,130,5,1B1F27|text,90,195,1,FFFFFF,A smile for you
```

<img src="https://github.com/MichalZaniewicz/esphome-esp32-s3-box-3-va/raw/main/base/assets/canvas-example.png" width="320" alt="Canvas screen showing a smiley face and the caption A smile for you">

**Nothing is auto-corrected.** Every X/Y in the spec has to land the whole
element inside 0..320 / 0..240 on its own; the engine draws exactly what it
is told and does not shrink, wrap or shift anything back into view. This
was a deliberate choice over having the drawing code silently reposition
off-panel elements: a silent fix would mean what the model computed and
what actually appears on screen quietly diverge, which is worse to debug
than a visibly wrong drawing. The trade-off is that the model needs the
exact bounds up front, which is why the script below carries them in its
own field description rather than leaving them to a system prompt alone.

**Voice needs a script wrapper, not a bare call.** Calling the entity or the
service directly from Assist fails the same way the screen-switching select
did - Home Assistant's OpenAI Conversation integration does not reliably
call a parameterised action on its own. Create a script in Home Assistant
(Settings -> Automations & Scenes -> Scripts -> Add Script -> Edit in YAML),
with your own device's service name in place of the example (find it under
Developer tools -> Actions once `canvas.yaml` is flashed):

```yaml
alias: Draw on screen
description: >-
  Draws on the kitchen Box's screen. Canvas is exactly 320x240px, (0,0) top
  left. Nothing is auto-corrected - every element has to fit on its own.
fields:
  spec:
    name: Spec
    description: >-
      Canvas is EXACTLY 320x240px, (0,0) top-left. Nothing is auto-corrected -
      compute coordinates so every element fits inside 0..320 (X) and 0..240
      (Y) yourself. Elements separated by |, fields by comma.
      rect,X,Y,W,H,RADIUS,RRGGBB - keep X+W<=320 and Y+H<=240.
      circle,CX,CY,R,RRGGBB - keep CX-R>=0, CX+R<=320, CY-R>=0, CY+R<=240.
      text,X,Y,SIZE,RRGGBB,label - ONE line, never wraps; SIZE 0=16px tall
      (~8px/char), 1=24px (~12px/char), 2=40px (~20px/char) - keep
      Y+height<=240 and X+estimated width<=320, use SIZE 0 for long text.
      Always write numbers as digits ("20.3°C"), never spelled out in words.
      icon,X,Y,SIZE,RRGGBB,name - square, SIZE 0=24px or 1=48px - keep
      X+size<=320 and Y+size<=240. Icon names: sun cloud partly-cloudy rain
      pouring snow snow-rain fog hail lightning storm wind wind2 night alert
      thermometer humidity fire minus plus.
      Example: icon,140,70,1,FFD700,sun|text,60,140,1,FFFFFF,Sunny
    required: true
    selector:
      text:
sequence:
  - action: esphome.esp32_s3_box_3_va_draw_on_screen   # <- your device's service
    data:
      spec: "{{ spec }}"
mode: single
```

Expose the **script** to your Assist pipeline's conversation agent - never
the raw entity or the bare service, for the same reason as the four
screen-switching buttons above.

**Tap or swipe the drawing to dismiss it.** The device snapshots exactly
what was on screen (`idle_pos`, `idle_page_idx`, `idle_alt`) the moment Home
Assistant first puts the drawing up, and restores precisely that on
dismissal - not just "the next carousel stop". Writing an empty spec clears
every shape but does not itself switch the screen away; only a non-empty
spec claims it.

**Example instructions for the conversation agent** - the full text, not a
summary, ready to paste as-is into your Assist pipeline's LLM integration
wherever it takes a system prompt (adjust the screen-switching paragraph if
you only installed one of the two packages):

```
You control a kitchen display. You can switch what it shows and draw on it.

SWITCHING SCREENS: press one of the four buttons - "Show home screen",
"Show weather screen", "Show thermostat screen", "Show media screen".
Each one only ever does the one thing its name says.

DRAWING: call the "Draw on screen" script with a `spec` field. The canvas
is EXACTLY 320x240 pixels, (0,0) is the top-left corner, and NOTHING is
auto-corrected - you must compute every coordinate yourself so each
element fits entirely inside 0..320 (X) and 0..240 (Y) before calling the
script. An element that runs past an edge is simply invisible past that
edge, not shrunk or moved back into view.

Format: elements separated by "|", fields within one element separated by
",". Four element types:

  rect,X,Y,W,H,RADIUS,RRGGBB
    A filled rectangle (RADIUS 0 = square corners). Keep X+W<=320 and
    Y+H<=240.

  circle,CX,CY,R,RRGGBB
    A filled circle, centre and radius. Keep CX-R>=0, CX+R<=320,
    CY-R>=0, CY+R<=240.

  text,X,Y,SIZE,RRGGBB,label text
    ONE line, it never wraps. SIZE 0 is 16px tall (roughly 8px per
    character), SIZE 1 is 24px tall (roughly 12px per character), SIZE 2
    is 40px tall (roughly 20px per character). Keep Y+height<=240 and
    X+(character count x px/char)<=320 - use SIZE 0 for anything longer
    than a few words. Always write numbers as digits ("20.3°C"), never
    spelled out in words.

  icon,X,Y,SIZE,RRGGBB,name
    One Material Design icon, drawn as a square. SIZE 0 is 24px, anything
    else is 48px. Keep X+size<=320 and Y+size<=240. `name` must be one of:
    sun, cloud, partly-cloudy, rain, pouring, snow, snow-rain, fog, hail,
    lightning, storm, wind, wind2, night, alert, thermometer, humidity,
    fire, minus, plus.

Colour is always six hex digits, no "#". A bar chart is just rects of
different heights, bottom-aligned - there are no diagonal lines.

Example - a small sun over "Sunny":
  icon,140,70,1,FFD700,sun|text,60,140,1,FFFFFF,Sunny

Example - three bars of a chart with labels underneath:
  rect,20,140,20,60,0,FF8A3D|rect,50,120,20,80,0,FF8A3D|rect,80,90,20,110,0,FF8A3D|text,20,205,0,8FA6C0,6|text,50,205,0,8FA6C0,12|text,80,205,0,8FA6C0,18
```

The script's own field description carries the identical bounds, so they
still apply even if this system-prompt text gets trimmed or forgotten
later - belt and braces, not a substitute for one another.

### Assistant picker

`base/faces/picker.yaml` adds an **"Assistant"** select carrying four characters,
swapped at runtime - artwork, geometry and colours together - with the choice
restored after a reboot. Name them with `assistant` plus `pick_2`, `pick_3` and
`pick_4`; the four have to differ, and only characters with artwork can be
picked. Four rather than all of them because each one's PNG costs 150 KB of
flash whether or not it is ever shown, so which four is a compile-time decision
while switching between them is not.

### Shopping list

<p align="center"><img src="https://github.com/MichalZaniewicz/esphome-esp32-s3-box-3-va/raw/main/base/assets/shopping.png" width="300" alt="Shopping list screen"></p>

`base/screens/shopping.yaml` is a carousel stop showing what is still to buy on
a Home Assistant to-do list - a header bar with a cart and a count, and a
rounded card with one row per item, scrolling vertically with a finger past
five rows; a thin scrollbar and a chevron at the bottom show there is more.
Up to 20 rows, then "+N more". Sideways swipes still move the carousel. Adding and
ticking items off stays with Assist and the HA app; the screen only shows.

The box fetches the items itself (`todo.get_items`), so the only thing to set
up is **"Allow the device to perform Home Assistant actions"** on the device
page, which the media and thermostat screens need anyway. It refreshes when the
list's count changes and every time the screen comes into view. It also adds a
**"Show shopping list"** button for Assist to press by voice.

| Substitution | Default | What it does |
|---|---|---|
| `shopping_entity` | `todo.shopping_list` | The to-do list to show. |
| `shopping_title`, `shopping_empty`, `shopping_more` | English | Set by the language package. |
| `shopping_font_size` | `20` | Item text size. Rows are 38 px tall, so much above 24 crowds them. |
| `shopping_accent_color` | `accent_color` | Cart icon, item dots, count pill, scrollbar, chevron. |
| `shopping_bg_color`, `shopping_bar_color`, `shopping_card_color`, `shopping_line_color`, `shopping_title_color`, `shopping_muted_color`, `shopping_item_color` | dark greys / white | The rest of the palette. |

### Calendar

<p align="center"><img src="https://github.com/MichalZaniewicz/esphome-esp32-s3-box-3-va/raw/main/base/assets/calendar.png" width="300" alt="Calendar screen"></p>

`base/screens/calendar.yaml` is a carousel stop showing the next few days from
one or more Home Assistant calendars, in the shopping list's look: a header bar
with a calendar icon and a count, then a heading per day ("Today", "Tomorrow",
then the weekday, each with its date) and the events under it. A timed event
shows its start time, an all-day event a dot, and an event that is on right now
has its time in the accent colour. Finished events drop off. Past five or so
rows the list scrolls with a finger; sideways swipes still move the carousel.
Up to 18 rows (headings included), then "+N more".

Several calendars are merged into one list in time order, and an event copied
from one calendar into another (same title, same start) shows once. Times are
converted to the box's own time zone, whatever offset a calendar reports.

The box fetches the events itself (`calendar.get_events`), so the only thing to
set up is **"Allow the device to perform Home Assistant actions"** on the device
page. It asks when the screen comes into view and every five minutes while it
stays there. It also adds a **"Show calendar"** button for Assist to press by
voice.

Pick calendars with a handful of events a day: Home Assistant sends every
event's full description with it, and there is no way to ask for less, so a
school timetable or an announcements feed is a lot of text for the box to read
and nothing it would show.

| Substitution | Default | What it does |
|---|---|---|
| `calendar_entities` | `calendar.calendar` | One calendar or several, comma separated: `calendar.family, calendar.personal`. |
| `calendar_days` | `4` | How many days, counted in local midnights: today and the next three. |
| `calendar_time_format` | `%H:%M` | A strftime format for the times. The column is 54 px wide: fits "23:59", not "11:59 PM". |
| `calendar_title`, `calendar_empty`, `calendar_today`, `calendar_tomorrow`, `calendar_more` | English | Set by the language package, along with the `weekday_names` and `month_names` the home screen uses. |
| `calendar_font_size` | `18` | Event title size. Rows are 36 px tall. |
| `calendar_accent_color` | `accent_color` | Calendar icon, day headings, count pill, the time of an event that is on now, scrollbar, chevron. |
| `calendar_allday_color` | `0xFFB547` | The dot in place of a time for an all-day event. |
| `calendar_bg_color`, `calendar_bar_color`, `calendar_line_color`, `calendar_title_color`, `calendar_muted_color`, `calendar_item_color` | dark greys / white | The rest of the palette. |

### Action tiles

<p align="center"><img src="https://github.com/MichalZaniewicz/esphome-esp32-s3-box-3-va/raw/main/base/assets/tiles.png" width="300" alt="Action tiles screen"></p>

`base/screens/tiles.yaml` is a screen of up to six buttons that run something
in Home Assistant. Each tile is a label, a Material Design icon and one entity:
it lights while the entity is `on`, `open`, `opening`, `playing`, `home` or
`unlocked`, is dark for anything else, and dims and ignores taps while the
entity is unavailable. Tiles with no entity are not drawn; up to three make one
row of tall tiles, four to six make two rows.

A tap runs `tile_N_action` on `tile_N_target`. Left at `auto`, the action
follows the target's domain: `scene.turn_on` for a scene, `button.press` or
`input_button.press` for a button, `lock.lock` / `lock.unlock` for a lock, and
`homeassistant.toggle` for everything else (a script starts, and stops if it
is still running; switches, lights, fans, covers and input booleans toggle).
A named action receives `entity_id` and nothing more.

Needs **"Allow the device to perform Home Assistant actions"** on the device
page; without it every tap is dropped silently.

| Substitution | Default | What it does |
|---|---|---|
| `idle_page_below` | `${idle_page}` | Set to `page_tiles` to reach the tiles one swipe up from home. A core substitution, see [Gestures](#gestures). |
| `tiles_skip` | `"true"` | `"false"` makes the screen a carousel stop instead of a vertical neighbour. |
| `tile_N_label` (N = 1-6) | empty | Text under the icon. About ten characters fit; a longer one ends in "...". |
| `tile_N_icon` | `"\U000F0425"` (power) | A Material Design Icons code point in double quotes, from [pictogrammers.com/library/mdi](https://pictogrammers.com/library/mdi/): `F058F` is written `"\U000F058F"`. Each tile compiles in its own glyph only. |
| `tile_N_entity` | `none.none` | The entity the tile shows. `none.none` means no tile. |
| `tile_N_action` | `auto` | The action a tap runs, `domain.action`. |
| `tile_N_target` | `${tile_N_entity}` | The entity the action is sent to, when it is not the one the tile shows. |
| `tiles_title` | `Controls` | Heading. Set by the language package. |
| `tiles_tile_on_color`, `tiles_tile_off_color`, `tiles_tile_pressed_color` | `0x2E6F5E`, `0x161A22`, `0x2A3442` | Tile background lit, dark, and under a finger. |
| `tiles_icon_on_color`, `tiles_icon_off_color`, `tiles_icon_dead_color` | `0xFFFFFF`, `0xBFD2DA`, `0x3A3A3A` | Icon lit, dark, and unavailable. |
| `tiles_bg_color`, `tiles_title_color`, `tiles_label_color`, `tiles_tile_radius` | settings screen's | The rest, matching the settings screen. |

### Home status line

`base/screens/home-status.yaml`, listed after `home.yaml`, shows one entity in
home's hint line under the clock: prefix, state, suffix. While the entity is
unknown or unavailable the value reads `--`. With `home-styles.yaml` every
style gives the line a place: under the big clock (Big), a third line in the
column (Terminal, RightCol), above the clock (Stack), under the readings
(Dashboard), level with "Outside" (Corner), and under a second divider in the
Station family, whose indoor strip moves up 18 px to make room. It takes the
style's climate colour; Station Aura, whose captions are near black, gives it
the accent. Without this package no style changes. For two values in one line,
make a template sensor in Home Assistant and point this at it.

| Substitution | Default | What it does |
|---|---|---|
| `home_status_entity` | `none.none` | The entity to show. |
| `home_status_prefix` | empty | Text before the state, e.g. `"Return "`. |
| `home_status_suffix` | empty | Text after it, e.g. `" °C"`. |

### Notifications

<p align="center"><img src="https://github.com/MichalZaniewicz/esphome-esp32-s3-box-3-va/raw/main/base/assets/notify.png" width="300" alt="A full-screen notification"></p>

`base/screens/notify.yaml` puts a message from Home Assistant on screen full
screen: a big icon in the accent colour, a large title, the details under it,
and a countdown bar along the bottom. It sits on LVGL's top layer, so the page
underneath never changes and the box is exactly where it was when it goes.

| Action | Fields | What it does |
|---|---|---|
| `esphome.<device>_show_notification` | `title`, `message`, `icon`, `seconds` | Shows it. Home Assistant makes every field required, so pass `""` for any you do not need. A second call replaces the first and gets its own full time. |
| `esphome.<device>_hide_notification` | none | Clears it, for an automation that knows the event is over. |

- **`seconds`**: `0` uses the **Notification time** slider on the device page
  in HA (15 s on a fresh flash; 0 there means until tapped). `-1` keeps it until
  someone taps it, without a countdown bar. Any other number is that many
  seconds.
- **`icon`**: `bell` (also the fallback), `washer`, `dryer`, `dishwasher`,
  `stove`, `food`, `timer`, `door`, `doorbell`, `package`, `phone`, `car`,
  `cart`, `trash`, `vacuum`, `leak`, `rain`, `thermometer`, `light`, `info`,
  `alert`, `check`.
- **`message`**: `""` leaves the second line out.

A tap anywhere dismisses it. It never turns the screen on, so if an automation
switches the backlight off in an empty room, use `seconds: -1` for anything that
must be read; it will be waiting when the screen comes back. It is silent: pair
it with Home Assistant's own announce if it should be heard. With night mode on
it brings a dimmed screen up while it shows, for at most a minute.

| Substitution | Default | What it does |
|---|---|---|
| `notify_seconds_default` | `15` | The Notification time slider on a fresh flash. |
| `notify_icon_color`, `notify_bar_color` | `accent_color` | Icon and countdown bar. |
| `notify_bg_color`, `notify_title_color`, `notify_message_color`, `notify_track_color` | black / white / grey / dark grey | The rest. |

```yaml
- action: esphome.kitchen_show_notification
  data:
    title: "Laundry is done"
    message: "Time to hang it up"
    icon: washer
    seconds: 0          # the Notification time slider
```

### Media screen

`base/screens/media.yaml` is a carousel screen: **one swipe sideways from home**.
It shows what a Home Assistant player is doing - cover art fetched and decoded on
the device, title and artist, a progress bar, and previous / play-pause / next as
tap buttons acting on that player through Home Assistant. It watches any player,
not necessarily the box.

<img src="https://github.com/MichalZaniewicz/esphome-esp32-s3-box-3-va/raw/main/base/assets/media.png" width="320" alt="Media screen, one swipe sideways from home">

| Substitution | Default | What it does |
|---|---|---|
| `media_entity` | `${external_media_player_id}` | The player to watch. It follows the room's external speaker by default, so one line names both. Override it when they differ - a TV, another room, or the box's own player, which Home Assistant names `media_player.<name>_<friendly_name>` with both slugified. |
| `media_ha_base_url` | `http://homeassistant.local:8123` | Where the device fetches cover art from, when the player gives a path rather than a whole URL. It has to be an address the BOX can reach: `homeassistant.local` may resolve for your laptop and not for an ESP32. |
| `media_tick` | `1s` | How often the local clock advances the bar, and only while the page is on screen. |
| `media_idle_text` / `media_unknown_title` | `Nothing playing` / `Unknown` | Set by the language packages. |
| `media_bg_color`, `media_title_color`, `media_bar_fg_color`, … | dark blue-grey | The palette, one substitution per element. |

Three things worth knowing before blaming the screen:

- **Where Music Assistant and the Cast integration both publish a speaker, pick
  the Music Assistant one.** They are separate entities for the same hardware and
  they do not advertise the same things: the raw Cast entity offers no
  previous/next and no `media_duration`, so the two buttons stay dim and the
  progress bar has nothing to divide by. Measured on a Chromecast, 2026-07-26.
- **Dim buttons are usually correct, not broken.** The screen reads the player's
  `supported_features` and greys what it does not advertise, because Home
  Assistant answers an unsupported call with `ServiceNotSupported`, which from
  the sofa looks exactly like a dead screen.
- **A note instead of a cover** means no artwork, artwork in a format the
  on-device decoder does not speak, or a base URL the box cannot reach. The
  device log says which.

### Weather screen

`base/screens/weather.yaml` is a carousel screen: current conditions large - icon,
temperature, humidity and wind - over a row of up to seven days, each with its own
icon and high/low.

<img src="https://github.com/MichalZaniewicz/esphome-esp32-s3-box-3-va/raw/main/base/assets/weather.png" width="320" alt="Weather screen">

| Substitution | Default | What it does |
|---|---|---|
| `weather_entity` | `weather.home` | Where the current conditions come from. The state is the condition, and temperature, humidity and wind speed are read as attributes. This part needs nothing else. |
| `weather_forecast_entity` | `sensor.none` | The forecast helper described below. The default is not a real entity: the forecast row stays empty and the current conditions carry on working. |
| `weather_days_max` | `7` | Columns at most. Clamped to seven in code whatever you write, because that is how many slots the row has. |
| `weather_temp_suffix` / `weather_wind_unit` | `°` / `km/h` | Printed after the numbers. The numbers themselves are whatever Home Assistant reports, so a Fahrenheit setup says so here. |
| `weather_bg_color`, `weather_temp_color`, `weather_icon_color`, … | dark blue-grey | The palette, one substitution per element. |

**The forecast needs a helper, and there is no way around it.** Since Home
Assistant 2024.4 a weather entity does not carry its forecast in attributes; the
only route to one is the `weather.get_forecasts` service, which returns a
response - and an ESPHome device can call a service but cannot read what comes
back. So something in Home Assistant has to call it and park the answer where a
device can subscribe. A trigger-based template sensor does it:

```yaml
template:
  - trigger:
      - platform: time_pattern
        minutes: "/30"
      - platform: homeassistant
        event: start
    action:
      - service: weather.get_forecasts
        target:
          entity_id: weather.forecast_home
        data:
          type: daily
        response_variable: fc
    sensor:
      - name: VA weekly forecast
        state: >-
          {%- set days = fc['weather.forecast_home'].forecast[:7] -%}
          {%- set out = namespace(s=[]) -%}
          {%- for d in days -%}
            {%- set out.s = out.s + [ d.condition ~ ',' ~
                (d.temperature | round(0) | int) ~ ',' ~
                (d.templow | round(0) | int) ~ ',' ~
                (d.datetime | as_datetime | as_local).strftime('%a') ] -%}
          {%- endfor -%}
          {{ out.s | join('|') }}
```

What matters is the format, not the template: one entry per day, fields
comma-separated, days pipe-separated.

```
condition,high,low,Day|condition,high,low,Day|...
partlycloudy,30,21,Sun|rainy,23,16,Mon|sunny,28,16,Tue
```

`condition` is Home Assistant's own vocabulary, the temperatures are whole
numbers, and `Day` is printed under the icon exactly as it arrives - which is
also where the language of that row is decided. Seven days of it fit inside Home
Assistant's 255-character limit for a state with room to spare.

**How many days is not yours to choose.** Integrations return what they return:
met.no gives six, others five or ten. The screen draws a column per entry, hides
the rest and centres what is left, so the count can change from one day to the
next without anything being configured.

### Thermostat screen

`base/screens/climate.yaml` is a carousel screen: the target temperature large,
the room's own below it, a flame that lights only while the device is genuinely
heating, two arrows and a row of mode buttons.

<img src="https://github.com/MichalZaniewicz/esphome-esp32-s3-box-3-va/raw/main/base/assets/climate.png" width="320" alt="Thermostat screen">

| Substitution | Default | What it does |
|---|---|---|
| `climate_entity` | `climate.home` | The thermostat. Anything in the `climate` domain that reports a target temperature. |
| `climate_text_auto`, `climate_text_heat`, `climate_text_cool`, `climate_text_dry`, `climate_text_fan_only`, `climate_text_heat_cool`, `climate_text_off` | English | Labels only. Home Assistant's mode names are fixed vocabulary and are what the service is called with, so a language package changes the words without touching the names. |
| `climate_modes_max` | `5` | Mode buttons at most. Five 60 px buttons and their gaps fill 320 px exactly; clamped to five in code whatever you write. |
| `climate_settle` | `3000` | How long a tapped value stands before Home Assistant's own number wins again, in milliseconds. |
| `climate_bg_color`, `climate_target_color`, `climate_action_color`, … | dark blue-grey | The palette, one substitution per element. |

**Nothing has to be set up in Home Assistant.** Unlike the weather forecast, a
climate entity carries everything in plain attributes.

**The step, the limits and the modes are read, not configured.** `min_temp`,
`max_temp`, `target_temp_step` and `hvac_modes` all come off the entity, so a TRV
that takes whole degrees between 7 and 30 and offers auto/heat/off is respected
without configuration, and an air conditioner that adds cool, dry and fan_only
simply gets more buttons. Unused slots are hidden and the row is centred on what
is left. A mode outside Home Assistant's vocabulary still gets a button, labelled
with its raw name.

**Taps are optimistic on purpose.** The number moves the moment you press and
Home Assistant is called afterwards, instead of the screen waiting to be told
what happened. A round trip takes the better part of a second and a thermostat
gets tapped in bursts, so a screen drawing only what came back would drop two
taps in three and feel broken. The local value stands for `climate_settle` and is
then handed back to whatever Home Assistant reports - which is also what corrects
it if the call failed, or if somebody moved the same dial from their phone.

**Horizontal** is a carousel: home plus any extra idle-screen packages you
install, stepped through with a left or right swipe and wrapping at the ends. It
has no substitution - a screen joins the ring by being installed, in the order it
appears under `files:`, and home is always first. Adding one is a copy-paste; see
[base/screens/CAROUSEL.md](https://github.com/MichalZaniewicz/esphome-esp32-s3-box-3-va/blob/main/base/screens/CAROUSEL.md)
and the `carousel-example.yaml` beside it.

A conversation takes the screen as it always has and hands it back to whichever
screen you were reading when it finishes.

The home screen and the character packages add their own substitutions, covered
where they live:
[base/faces/README.md](https://github.com/MichalZaniewicz/esphome-esp32-s3-box-3-va/blob/main/base/faces/README.md) for characters,
[base/lang/README.md](https://github.com/MichalZaniewicz/esphome-esp32-s3-box-3-va/blob/main/base/lang/README.md) for language.
The home screen takes `room_temp_entity`, `room_hum_entity` and
`outdoor_temp_entity`.

## Display and boot screen

| Substitution | Default | What it does |
|---|---|---|
| `screen_restore_mode` | `ALWAYS_ON` | Backlight at boot. `ALWAYS_ON` so the boot screen is always visible; `RESTORE_DEFAULT_OFF` if the device should remember having been switched off. Note that `RESTORE_DEFAULT_ON` restores the saved state, so a screen switched off once stays off through every reboot. |
| `night_start_default` | `'22:00:00'` | Night mode: when the screen dims. A live `Night mode start` entity in HA; this is only its value on a fresh flash. A start later than the end crosses midnight. |
| `night_end_default` | `'06:30:00'` | Night mode: when it comes back. Live as `Night mode end`. |
| `night_level_default` | `'30'` | Night mode: how dim, in % of the Screen light. Live as `Night brightness`. The light is gamma corrected, so 30% already looks dim and much below 10% is effectively off. |
| `accent_color` | `0x3AFAE6` | Used by the boot animation. |
| `boot_palette` | six colours | Colours the boot dots cross-fade through. Any number of `0xRRGGBB` entries. |
| `boot_fade_steps` | `6` | Ticks per colour. |
| `boot_tick` | `150ms` | Boot animation rate. |

After "Starting..." the box shows a **hello screen** for 3.5 seconds - a
greeting for the time of day in the accent colour that fades in, an accent line
that grows under it, "How can I help?" below, all fading out again - and then
the idle screen. Once per boot: Home Assistant restarting
does not bring it back. A wake word during it goes straight to listening.

### Night mode

In the core, so every box has it, and **off** until the `Night mode` switch is
turned on in Home Assistant. Between `Night mode start` and `Night mode end` the
screen fades down to `Night brightness`. It comes back to the daytime level
while the assistant is doing anything - listening, thinking, replying, a ringing
timer, an error - and for a few seconds after, and for 15 seconds after a touch.
A touch that wakes the screen also reaches the UI as usual.

The daytime level is whatever the Screen light was at when night mode took over,
and it is handed back in the morning, through a reboot if need be. During the
night, night mode wins over the Screen brightness slider; switch it off to
override. A Screen switched **off** is left alone - night mode never turns the
screen on by itself.

## Text and fonts

| Substitution | Default | What it does |
|---|---|---|
| `font_family` | `Figtree` | Any Google Font. |
| `font_glyphsets` | `GF_Latin_Core` | 319 glyphs, covering Western **and** Central European Latin, so Polish, Czech, Hungarian and Turkish accents are already in. The Google Fonts glyphsets are increments rather than supersets: `GF_Latin_Plus` is 110 glyphs and is not a bigger `Core`, so list both rather than swapping one for the other. |
| `extra_glyphs` | superscripts | Characters to add on top of the glyphset. |
| `text_starting`, `text_no_wifi`, `text_no_ha`, `text_hello*`, `status_*` | English | Bare-core screen text. Normally set by a language package rather than by hand. |

## Things you should not need

**Pins.** All sixteen are substitutions, but they describe the ESP32-S3-BOX-3 and
only matter if you are porting to another board. See
[docs/HARDWARE.md](https://github.com/MichalZaniewicz/esphome-esp32-s3-box-3-va/blob/main/docs/HARDWARE.md).

**Phase ids** (`voice_assist_*_phase_id`). Internal numbering for the assistant
state machine.
