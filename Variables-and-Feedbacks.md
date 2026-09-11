# Variables and feedbacks

## Variables per transport

Every transport, every multitransport and the active transport provide the same set, prefixed with a key derived
from the name: `$(d3-show-control:default_time_tc)`, `$(d3-show-control:active_section_label)`.

| Variable | Meaning |
| --- | --- |
| `playmode` | Play, PlaySection, Loop or Stop |
| `playing`, `engaged` | true / false |
| `track` | Current track |
| `time_tc` | Playhead as HH:MM:SS:FF |
| `time_seconds` | Playhead in seconds (for expressions and triggers) |
| `time_hh`, `time_mm`, `time_ss`, `time_ff` | Playhead digits |
| `track_remaining_tc` | Time to the end of the track |
| `section_index`, `section_label` | Current section (number, and name or "Section N") |
| `section_elapsed_tc` | Elapsed in the section |
| `section_remaining_tc`, `section_remaining_seconds` | Remaining to the next section |
| `section_remaining_hh/mm/ss/ff` | Remaining digits |
| `next_section_index`, `next_section_label` | Next section |
| `cue_current`, `cue_next` | Last tag or note before the playhead, next one |
| `cue_next_remaining_tc` | Remaining to the next cue |
| `note_current`, `tag_current` | Last note / last tag before the playhead |
| `volume`, `brightness` | 0–100 % |
| `fps` | Frame rate in use |
| `tc_status`, `tc_source`, `tc_incoming`, `tc_incoming_hh/mm/ss/ff`, `tc_match` | Incoming timecode |

## Variables per machine

`m_<machine>_role`, `_state`, `_problems`, `_fps`, `_dropped_frames`, `_notifications`, `_alerts`, `_alert_count`.

## Global variables

| Variable | Meaning |
| --- | --- |
| `connected` | Connected to the session |
| `project`, `designer_version`, `session_mode` | Project name, Designer version, "Director + n actors" |
| `director` | Machine that currently is the Director |
| `active_transport` | Name of the active transport |
| `active_host`, `active_machine` | Host the commands go to and the machine answering there |
| `primary_host`, `primary_state` | Configured Director host and its role |
| `backup_host`, `backup_state` | Configured backup host and its role |
| `editor_host`, `editor_state`, `editor_lock` | Configured editor, its state and transport mode |
| `selected_layers` | Layers selected in the Designer GUI |
| `master_output`, `fade_duration` | Master output state and fade duration |
| `failover_preset` | Failover matrix preset currently applied |
| `dropped_frames` | Dropped video frames of all machines |

## Feedbacks

| Feedback | Use |
| --- | --- |
| Director connected | Grey out everything while the session is away |
| Play mode is, Playing, Engaged | Transport tiles |
| Current track is, Current section is, Next section is | Highlight the button of the section you are in or about to enter |
| Current cue is, Next cue is | Cue lists on buttons |
| Warning: next section in less than, Warning: end of track in less than | Orange, optionally blinking, countdown warnings |
| Timecode matching, Timecode source is, Receiving timecode | Timecode indicators |
| Master output is | Master tile |
| Machine alert | Red machine tiles until acknowledged |
| Dropped frames | Threshold on the sum of all machines |
| Host state is | Director / backup / editor tiles by role |
| Commands go to the editor host, Commands go to the backup host | Show where commands go |
| Editor: locked to Director | Editor mode tile |

Feedbacks that depend on the playhead are re-evaluated when the section or cue changes and at most four times a
second for the countdowns; the blinking ones tick twice a second even while the transport is stopped.
