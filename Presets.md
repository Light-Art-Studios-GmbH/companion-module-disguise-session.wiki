# Presets

All presets are Companion 5 **layered** tiles: a small header line (which transport, which value), a large main
value and a footer with context. Colours are dark and quiet; green means playing, orange means warning, red means
alert. Rotary tiles work on Stream Deck+ knobs.

## Session, Director and master

Director status (green while connected), project and Designer version, where commands go, Director host and
backup host (role as text, press = switch), master fade up / fade down toggle, master hold, save project.

## Editor

Send commands to Editor, Send commands to Director, editor lock toggle (shows "locked to Director" or
"independent").

## Machines (health, failover)

Per machine: a health tile (role, fps, dropped frames; red on alerts, press = acknowledge) and an alerts tile with
the alert text. Per understudy pair: _Failover replace &lt;target&gt; by &lt;understudy&gt;_ and _Failover restore
&lt;target&gt;_. Plus _Acknowledge all alerts_ and _Failover: apply default routing_.

## Active transport

The largest group; every tile follows whatever transport is active in Designer.

| Row | Tiles |
| --- | --- |
| Control | Play, Stop, Play to end of section, Loop section, Return to start, Next section, Restart section, Previous track, Next track, Engage / disengage, Play / stop toggle |
| Displays and warnings | Time, Current section, Current cue (tag), Current note, Next section (press = jump), Elapsed in section, Next cue in, Next section in (warning), End of track in (warning) |
| Big digits | Time hours / minutes / seconds / frames, Next section in hours / minutes / seconds / frames |
| Transport timecode input | Timecode input (source, status), Timecode matching indicator, input digits |
| Cues and jumps | Go to cue, Go to note, Go to MIDI tag, Go to timecode tag (edit the value on the button), Section back, Section forward (delta editable) |
| Volume and brightness | Rotary volume and brightness (turn ±1 %, press 100 %), +5 %, −5 %, 0 % |
| New layers | One tile per common layer type, created at the playhead |
| Layer clipboard | Duplicate, Copy, Cut, Paste at the playhead |
| Selected layer | Fit to content, Fade in, Fade out, Fade here, Clear keys, Assign blend mode, Assign mapping, Play mode Normal / Locked, At end point Loop / Pause |
| Sections, tags, time | Split / merge section, crossfade, add cue / MIDI / timecode tag, add note, insert / remove time |
| Notes | Take note |

## Multitransports

One _Control_ row per multitransport; the command goes to all members.

## Transports

One full group per transport with the same rows as the active transport (without the layer tools, which always
address the active transport).
