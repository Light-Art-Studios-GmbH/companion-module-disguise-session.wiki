# Sections and cues

The module reads the sections, tags and notes of every track (the annotations of the session API) and keeps them
in sync with the playhead. That makes possible what plain OSC cannot: it knows _which_ section and cue the playhead
is in, how long until the next one, and where a named cue lives.

## A real "back" key

**Jump sections (relative to the current one)** jumps to the _start_ of the section `delta` sections away:

| delta | Result |
| --- | --- |
| `-1` | Start of the previous section – no matter where the playhead is inside the current one. |
| `0` | Restart the current section. |
| `+1` | Start of the next section. |
| `-10` | Ten sections back. |

Designer's own "previous section" first jumps to the start of the current section; the relative jump is what an
operator expects from a back key. The play mode after the jump (play, play section, stop, …) is an option.

## Go to cue, note, tag or section by text

**Go to cue / note / tag / section by text** searches the current track and jumps there:

- **Cue tags** (`12`, `1.50`) – numbers are compared numerically, so `1` finds a `1.00` cue.
- **MIDI tags** and **timecode tags**.
- **Notes** – the beginning of the note text.
- **Sections** – by name (the note on the section start) or by index.

With _Also search the other tracks_ the transport switches to the track that contains the cue first. The presets
_Go to cue_, _Go to note_, _Go to MIDI tag_ and _Go to timecode tag_ carry the search text on the button; edit the
text and you have a cue key.

**Go to section** (index or name), **Go to time** (seconds or `HH:MM:SS:FF`) and **Go to track** complete the set.

## Displays

Per transport the module publishes (see [Variables and feedbacks](Variables-and-Feedbacks)):

- current section (`section_index`, `section_label`), elapsed and remaining time in it,
- next section (`next_section_index`, `next_section_label`),
- current and next cue (`cue_current`, `cue_next`, `cue_next_remaining_tc`), current note and tag,
- time to the end of the track.

The preset rows _Displays and warnings_ and _Big digits_ show them as tiles: time, current section, current cue,
current note, next section (press = jump there), elapsed in section, next cue in, next section in, end of track in,
and single digits (hours, minutes, seconds, frames) for time and next-section countdown to build large displays
across several buttons.

## Warnings

_Warning: next section in less than_ and _Warning: end of track in less than_ turn true during the last seconds
before the next section or the end of the track. The tiles use them to turn orange and blink; the threshold is the
configuration field _Warning threshold for presets_, and every feedback can carry its own value.
