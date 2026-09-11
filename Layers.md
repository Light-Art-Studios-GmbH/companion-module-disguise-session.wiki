# Layers

The layer and section tools edit the track of the **active transport** – the one visible in Designer – through
Live Update. Each button press runs exactly one Python expression on the Designer host the commands go to. There is
no undo; Designer shows the result immediately.

## New layers

**Layer: add new layer at the playhead** creates a layer of any Designer module type on the current track. The type
list comes from Designer itself with Designer's own names (Video, Colour, Bitmap, Notch, RenderStream, …). Options:
name, start (playhead or a time), length in seconds or _until the next section_.

By name, layers can also be **duplicated**, **enabled / disabled**, **moved / resized** (start and length) and
**removed**.

The preset row _New layers_ has one tile per common type.

## Layer clipboard

**Layer: duplicate / copy / cut / paste the selection** works on the layers selected in the Designer GUI
(variable `selected_layers` shows them):

- **Duplicate** copies the selected layers in place.
- **Copy** remembers the selection; **Paste at the playhead** duplicates the remembered layers at the playhead.
- **Cut** remembers the selection; **Paste** then _moves_ them to the playhead.

## Selected layer

These act on every selected layer:

| Tool | What it does |
| --- | --- |
| Fit to content | Sets the layer length to the length of its clip (frames ÷ fps ÷ speed for video, else Designer's resource duration). |
| Keyframe fade | Writes two opacity keyframes: from value → to value over a duration, anchored at the layer start, the layer end or the playhead. Presets: fade in at the start (0 → 1), fade out at the end (1 → 0). |
| Clear keyframes | Removes the keyframes of the property and makes it static again. |
| Blend mode | Assigns a blend mode (mix mode); the list comes from Designer. |
| Mapping | Assigns a mapping of the project. |
| Play mode | Normal or Locked. |
| At end point | Loop, Ping-pong or Pause. |
| Assign any field | Writes a static value into any field of the layer's module. |

Opacity is Designer's _Brightness_ field of the layer, which controls its alpha.

## Sections, tags and time

Also on the current track of the active transport:

- **Section: split / merge at the playhead** – split creates a section boundary at the playhead, merge removes the
  start of the current section.
- **Section: crossfade** – sets the crossfade of the section the playhead is in: undefined, or a fade with duration
  and _loop crossfade_.
- **Track: add tag / note at the playhead** – a cue, MIDI or timecode tag, or a note, with your text.
- **Track: insert / remove time at the playhead** – inserts or removes seconds, moving, stretching or leaving the
  layers.
