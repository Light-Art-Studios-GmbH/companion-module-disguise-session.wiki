# Timecode

## Frame-accurate variables

The playhead arrives through Live Update at 25 updates per second and is published as `time_tc`
(`HH:MM:SS:FF`), `time_seconds` and the single digits `time_hh`, `time_mm`, `time_ss`, `time_ff`. The frame rate
comes from the transport: its timecode format if it has one (25, 29.97 drop frame, 30, 50, …), else the project
refresh rate. `fps` shows the rate in use.

Variables are only re-published when the frame changes, so Companion is not flooded.

## Incoming timecode

If a transport has a timecode source (MTC, LTC, …), the module shows what the source sends:

| Variable | Meaning |
| --- | --- |
| `tc_source` | Source type, e.g. `MTC`, `LTC`, empty without a source |
| `tc_incoming` | The incoming timecode as the source sends it (also as `tc_incoming_hh/mm/ss/ff`) |
| `tc_status` | Designer's status text, e.g. "No matching timecode" |
| `tc_match` | `matching`, the status text, `no timecode` or `no source` |

The feedbacks _Timecode matching_ and _Timecode source is_ colour tiles accordingly; _Receiving timecode_ tells
whether timecode is arriving at all.

The preset row _Transport timecode input_ has the incoming timecode tile with source and status, a matching
indicator (green when the transport follows the incoming timecode) and the four digit tiles.

## Go to timecode

**Go to timecode (Designer native)** uses Designer's own `gototimecode` command with an `HH:MM:SS:FF` value and an
optional play mode; seconds are converted with the transport's frame rate, and tags can be ignored while jumping.
