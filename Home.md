# Designer Show Control (Disguise: Session API)

**Designer Show Control** is a Bitfocus Companion connection module for **disguise Designer**. It talks to the
session API of the Director – REST for commands and structure, the Live Update websocket for the running
playhead and for edits inside Designer – instead of OSC. Companion therefore sees the real state of the session
and can show and control it on Stream Decks, in triggers and on any Companion surface.

## What it can do

| Area | In short | Page |
| --- | --- | --- |
| Transports | Play, stop, sections, tracks, engage, volume, brightness – per transport, per multitransport or for the active transport | [Transports](Transports) |
| Sections and cues | A real "one section back", go to cue / note / tag / section by text, next-section countdowns, warnings | [Sections and cues](Sections-and-Cues) |
| Timecode | Frame-accurate variables, timecode input display with matching indicator, go to timecode | [Timecode](Timecode) |
| Master output and project | Fade up / fade down / hold with the project's fade duration, save and backup (Alt+W) | [Master output and project](Master-Output) |
| Machines and failover | Health per machine with acknowledgeable alerts, Director + backup host with automatic follow, failover replace / restore that also works when the Director is gone | [Machines and failover](Machines-and-Failover) |
| Editor | Send commands to an editor, lock it to the Director or let it run independently | [Editor](Editor) |
| Layers | New layers of any module type, clipboard of the GUI selection, fit to content, opacity keyframes, blend mode, mapping, play mode, section split / merge / crossfade, tags, insert / remove time | [Layers](Layers) |
| Notes | Append lines to Designer note lists or track notes, with time / section / track prefixes | [Notes](Notes) |
| Variables and feedbacks | The complete list | [Variables and feedbacks](Variables-and-Feedbacks) |
| Presets | Ready-made Companion 5 tiles for all of the above | [Presets](Presets) |
| How it works | REST, Live Update, one-shot Python, limits | [Architecture](Architecture) |
| Troubleshooting | Installation while not in the official list, connection problems, MTU | [Troubleshooting](Troubleshooting) |

## Quick start

1. Install the module and add the connection **Disguise: Session API**.
2. Enter the IP or hostname of the **Director**. A backup Director and an editor are optional.
3. Save. The connection status shows the machine it talks to and the Designer version.
4. Open the presets: drag the **Active transport** tiles onto a page and press play.

See [Setup](Setup) for the configuration fields and the host logic.

## Requirements

- Companion 5.0 or newer.
- disguise Designer with the session API (verified against r34.0.3 on an EX3+ Director with an understudy).
- Network access from Companion to the Director on the HTTP port (default 80).

Developed and maintained by Lucas Hoyer, Light Art Studios GmbH. MIT licence.
