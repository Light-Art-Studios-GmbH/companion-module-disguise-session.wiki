# Master output

Designer's master output has three states: **fade up** (normal), **fade down** (black) and **hold**. The module
switches them through Live Update on the Director, exactly like the buttons in Designer, using the project's fade
duration.

## Actions

- **Master: fade down / fade up / hold** – with a _toggle_ mode that flips between fade up and fade down.
- **Master: set fade duration** – changes the project's fade duration in seconds.

## Feedback and variables

- Feedback _Master output is_ (fade up / fade down / hold).
- Variables `master_output` and `fade_duration`.

## Presets

In the _Session, Director and master_ group: **Master: fade up / fade down (toggle)** shows the current state and
flips it, **Master: hold** freezes the output.
