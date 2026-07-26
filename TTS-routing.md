# TTS routing

A spoken reply can come out of the box, out of a Home Assistant media player
elsewhere in the house, or both. You choose at runtime in the `TTS output`
select, and `tts_output_default` sets what it boots with.

| Option | What happens |
|---|---|
| `This device` | The box speaks. Upstream behaviour, local decode included. |
| `External player` | Only `external_media_player_id` is heard. The box still fetches and decodes the reply - it has no choice, see below - so what actually makes the room quiet is the amplifier being switched off for the length of it. |
| `Both` | Both, at the cost of the local decode. |

This routes **spoken replies only**. Home Assistant announcements and Music
Assistant are unaffected either way: they go through the `speaker_media_player`
component directly.

The timer alarm always rings on the box, whatever this is set to. Only there does
it repeat until silenced and stop when you tap the screen, neither of which a
remote speaker can offer, because the box cannot tell when one has finished.

## Why `External player` cuts the amplifier instead of the playback

That middle row looks like a mistake and is not. It is worth reading before
anyone "simplifies" it.

With a `media_player:` attached to `voice_assistant:`, ESPHome does not merely
hand you the TTS URL at `TTS_END`. It *also* calls the media player with that URL
itself (`voice_assistant.cpp`: `media_player_->make_call().set_media_url(url)`),
so the box downloads and decodes the audio locally no matter what `on_tts_end`
does. On long replies that local download-and-decode is the suspected cause of
the device rebooting mid-answer, so detaching the media player looks like the
clean fix.

It is not, because the attachment does more than play audio.
`get_feature_flags()` only advertises `ANNOUNCE` when a media player is present,
and Home Assistant only asks a satellite for its configuration - which is where
the wake word list lives - inside `if feature_flags & ANNOUNCE`. A satellite with
no media player therefore shows **no wake word picker in Home Assistant** and
never leaves `responding`.

So the media player stays attached and the box downloads and decodes **every**
reply, whatever the routing says. That is measurable rather than theoretical:
`media_player.<device>` goes to `playing` for the length of every one.

Cancelling that playback was tried and does not work. The fetch alone has been
measured at sixteen seconds, a stop issued while it is still downloading is
discarded, and a forty-five second retry loop killed nothing. The loop is still
there and still tries, because when it does land it saves the decode - but it is
not what makes the box quiet.

What makes it quiet is the **amplifier**: `External player` switches off the
GPIO46 enable line for the length of the reply, so the decode runs untouched and
the room simply does not hear it. Three separate paths switch it back on and two
of them are unconditional, because an amplifier stuck off would take the timer
alarm and the wake beep with it.

Deliberately **not** `speaker.mute_on`. That was tried on 2026-07-22: the next
pipeline went to `listening` and never came out, and the mechanism was never
understood. The codec is left alone entirely.

## Holding the talking animation

When the reply plays on an external speaker the box hears nothing back, so it
cannot know when the speaker has finished. **It asks Home Assistant instead**:
the same entity is already named, so one text sensor subscribes to its state and
the talking animation stops when the speaker does.

The estimate is still there, as the **deadline** rather than the schedule:

    tts_hold_lead_ms + tts_hold_base_ms + reply_length * tts_hold_ms_per_char

capped at `tts_hold_max_ms` and counted from when the reply started, not from
when the wait began. `tts_hold_lead_ms` covers the second or so a cast speaker
spends buffering before it makes any sound, during which the box is already
animating. Two cases fall back to it entirely: a player whose state is unknown
or unavailable, and one that never reports `playing` at all - some speakers say
`off` throughout, and trusting that would end the hold about four seconds in,
letting the wake word back while the room is still being talked at. Raise the
per-character figure if the mouth stops moving before the speaker does.

All of these are in the [Configuration](Configuration) reference.
