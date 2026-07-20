# TTS routing

A spoken reply can come out of the box, out of a Home Assistant media player
elsewhere in the house, or both. You choose at runtime in the `TTS output`
select, and `tts_output_default` sets what it boots with.

| Option | What happens |
|---|---|
| `This device` | The box speaks. Upstream behaviour, local decode included. |
| `External player` | Only `external_media_player_id` speaks. The box starts the local playback and immediately stops it. |
| `Both` | Both, at the cost of the local decode. |

This routes **spoken replies only**. Home Assistant announcements and Music
Assistant are unaffected either way: they go through the `speaker_media_player`
component directly.

The timer alarm always rings on the box, whatever this is set to. Only there does
it repeat until silenced and stop when you tap the screen, neither of which a
remote speaker can offer, because the box cannot tell when one has finished.

## Why `External player` starts a playback only to stop it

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

So the media player stays attached, and `on_tts_end` cancels the local playback
the moment ESPHome starts it. The box advertises everything it should, and still
never fetches a long reply it was not going to play.

## Holding the talking animation

When the reply plays on an external speaker, the box hands over a URL and never
hears the result, so it cannot know when the speaker has finished. The talking
animation is held for an estimate instead:

    tts_hold_lead_ms + tts_hold_base_ms + reply_length * tts_hold_ms_per_char

capped at `tts_hold_max_ms`. `tts_hold_lead_ms` covers the second or so a cast
speaker spends buffering before it makes any sound, during which the box is
already animating. Raise the per-character figure if the mouth stops moving
before the speaker does.

All of these are in the [Configuration](Configuration) reference.
