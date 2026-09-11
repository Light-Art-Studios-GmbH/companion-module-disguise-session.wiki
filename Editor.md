# Editor

A third host can be a Designer **editor** of the session – the machine an operator programs on while the Director
runs the show.

## Sending commands to the editor

The tiles **Send commands to Editor** and **Send commands to Director** (action _Connection: use host_) choose
where commands and the live data come from. While the editor is selected, following the Director is paused; the
variable `active_host` and the feedback _Commands go to the editor host_ show the state.

The layer tools ([Layers](Layers)) use the layer selection of the Designer GUI on the host the commands go to, so
select the editor before working on layers there.

## Lock to Director / independent

An editor either follows the Director's transport (locked) or plays independently. **Editor: lock to Director /
independent playback** switches that – always on the configured editor, no matter where commands currently go.
The toggle tile shows the current mode (feedback _Editor: locked to Director_, variable `editor_lock`).

## Notes

- Editors that drop out of the session's live sync cannot be detected or re-synced through the session API; the
  editor host then shows as online but its data stops moving.
- Designer notes written through the module always go to the host the commands go to; Designer keeps notes per
  machine.
