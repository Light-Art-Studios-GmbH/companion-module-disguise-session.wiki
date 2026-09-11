# Transports

## Choosing the transport

Every transport action and feedback has a **Transport** option:

- **Active transport** – whatever transport is active in Designer. The presets in the _Active transport_ group use
  this, so one set of buttons follows the operator.
- **All transports**.
- **One transport** by name.
- **One multitransport** – the command is sent to all of its members; the multitransport's own variables and
  feedbacks combine the members.
- **A typed name** – case-insensitive; `$(…)` variables work in expression mode, so a button can address a
  transport chosen elsewhere.

Every transport, every multitransport and the active transport get the same variables, prefixed with a key derived
from the name (`default_…`, `imag_screens_…`, `active_…`).

## Actions

| Action | Notes |
| --- | --- |
| Play, Stop | Designer's play / stop. |
| Play to end of section | Plays and stops at the next section. |
| Loop section | Loops the current section. |
| Return to start | Playhead to the start of the track. |
| Play / stop (toggle) | One button for both. |
| Next / previous section (Designer native) | Designer's own commands. |
| Jump sections (relative) | See [Sections and cues](Sections-and-Cues). |
| Go to section, cue / note / tag by text, time, track | See [Sections and cues](Sections-and-Cues). |
| Next / previous track | Walk the setlist. |
| Engage / disengage | Engage, disengage or toggle. |
| Volume: set / adjust, Brightness: set / adjust | Absolute value in percent, or a relative step. Both work on rotary knobs (turn = ±1 %). |

Every command is sent to the host currently selected (Director, backup or editor). Commands that Designer refuses
are logged with Designer's own error text.

## Feedbacks

_Play mode is_ (Play, PlaySection, Loop, Stop), _Playing_, _Engaged_, _Current track is_, _Receiving timecode_.
The transport tiles use them: play is green while playing, the section tile glows while looping, engage shows its
state as text.

## Presets

The _Control_ row of each transport group: Play, Stop, Play to end of section, Loop section, Return to start, Next
section, Restart section, Previous / next track, Engage / disengage, Play / stop toggle. Levels have their own row:
Volume and Brightness as rotary tiles (turn ±1 %, press = 100 %) plus +5 %, −5 % and 0 % tiles.
