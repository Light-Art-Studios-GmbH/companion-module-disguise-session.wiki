# Notes

Designer keeps free-text notes: the **note lists** shown in the Notes widget and one **note per track**. The module
can append lines to both – handy for logging cues, problems or remarks during rehearsals without touching the mouse.

## Action

**Notes: add a line to a note list or the track note**

| Option | Meaning |
| --- | --- |
| Target | _Note of the current track_ (the track shown in the GUI), a specific track, or one of the project's note lists (offered as a dropdown; a typed name must match a list). |
| Text | The line to append. Variables and expressions work, so the text can carry anything Companion knows. |
| Prefix parts | Any combination, in order: date and time, time of day, transport timecode, transport name, track name, section. |

A line looks like `00:00:32:00 | track 1 | Section 2 | Check this`.

## Preset

**Take note** in the _Active transport_ group writes to the note of the current track with the transport timecode as
prefix. Edit the text on the button, or change target and prefixes in the action.

Notes are written on the host the commands go to; Designer keeps notes per machine. Lines written by the module are
ordinary note paragraphs and can be edited or deleted in Designer.
