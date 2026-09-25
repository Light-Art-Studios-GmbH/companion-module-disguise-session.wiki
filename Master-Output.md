# Master output and project

## Master output

Designer's master output has three states: **fade up** (normal), **fade down** (black) and **hold**. The module
switches them through Live Update on the Director, exactly like the buttons in Designer, using the project's fade
duration.

### Actions

- **Master: fade down / fade up / hold** – with a _toggle_ mode that flips between fade up and fade down.
- **Master: set fade duration** – changes the project's fade duration in seconds.

### Feedback and variables

- Feedback _Master output is_ (fade up / fade down / hold).
- Variables `master_output` and `fade_duration`.

## Saving the project

**Project: save and backup** saves the project file and writes a backup – the same as pressing Alt+W in Designer.
The action has one option, the save mode:

| Save mode | Behaviour |
| --- | --- |
| Interactive | The same as Alt+W: saves and backs up, and Designer shows its confirmation on screen. |
| Silent | Saves and backs up without a confirmation – the same call Designer's autosave uses. |

The save runs on the host the commands go to – normally the Director.

## Presets

In the _Session, Director and master_ group: **Master: fade up / fade down (toggle)** shows the current state and
flips it, **Master: hold** freezes the output, and **Save** saves and backs up the project (interactive mode; change
the mode in the button's action).
