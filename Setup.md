# Setup

## Configuration fields

| Field | Default | Meaning |
| --- | --- | --- |
| Director IP / hostname | – | The machine running Designer as Director. |
| Understudy / backup Director | – | Second machine of the session. Both are watched; with _Follow the Director_ commands move to whichever machine currently is the Director. |
| Editor | – | An editor of the same session. Selected with the action _Connection: use host_ or the Editor tiles. |
| Follow the Director automatically | on | Switch to the machine that reports itself as Director, and back. |
| HTTP port | 80 | Port of the session API. |
| Warning threshold for presets | 10 s | The "remaining" tiles turn orange this many seconds before the next section or the end of the track. |
| Read the cues of all tracks | on | Also read the tags, notes and sections of tracks that are not on a transport, so _Go to cue_ can search across tracks. |

Everything else is fixed on purpose: the Live Update interval is 40 ms (25 updates per second, frame-accurate
timecode variables), the session structure is re-read every 10 s, and the timecode frame rate follows the
transport (its timecode format, else the project refresh rate).

## Hosts

The module knows up to three hosts of one session:

- **Director** – the primary host. Commands and live data go here by default.
- **Backup** – the understudy of the Director. Its role is probed every few seconds (understudy, Director,
  offline). With _Follow the Director_ the module switches to it when the Director goes away and switches back
  when the Director returns (see [Machines and failover](Machines-and-Failover)).
- **Editor** – a Designer editor. Commands are only sent there when you choose it (see [Editor](Editor)).

The variables `active_host` and `active_machine` show where commands go; `primary_state`, `backup_state` and
`editor_state` show the role of each configured host. The feedback _Host state is_ colours tiles by role.

## Connection status

- **OK** – "director-1 (192.168.1.10, director) · Designer r34.0.3": the machine answering, its role and version.
- **Connecting** – the session API does not answer yet. Designer must be running on the Director; the API only
  exists while a project is open.
- **Connection failure** – no host reachable. Check the address and the HTTP port.

## Refresh

Transports, tracks, sections, notes, tags and health are re-read every 10 s. New sections or notes created in
Designer show up after that time, or immediately with the action _Refresh session_.
