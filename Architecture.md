# Architecture

## Two channels to Designer

```mermaid
flowchart LR
  C[Companion] -- "REST /api/session/…" --> D[Designer Director]
  C -- "Live Update websocket" --> D
  C -. "probe / commands" .-> B[Backup Director]
  C -. "probe / commands" .-> E[Editor]
```

- **REST** (`/api/session/transport`, `status`, `failover`) answers the structure of the session – transports,
  tracks, sections, tags, notes, machines, health – and executes the transport commands (play, stop, go to, engage,
  volume, brightness, timecode). The module re-reads the structure every 10 s and after every command that could
  have changed it.
- **Live Update** delivers the running playhead of every transport at 25 updates per second together with play
  state, track, timecode status and levels, and Director-wide values (master output, fade duration, layer types,
  mappings, note lists, GUI selection, editor lock).

## One-shot Python

Everything the REST API does not offer – master fade, layer creation, keyframes, sections, tags, notes, editor
lock, the internal failover command – is executed as a Python expression through Live Update. Designer evaluates
subscribed expressions repeatedly, so the module wraps each command in a guard that makes it run exactly once per
button press and unsubscribes as soon as the reply arrives. Designer's error text is logged when an expression
fails.

## Hosts and roles

Up to three hosts are configured. Every few seconds the module asks each of them who they are (machine name,
Director mode, editor mode, editor lock) and reads the session list on the active host. Commands and the Live
Update subscription follow the host selected by the follow logic or by the _Connection: use host_ action.

## Variables

Transport variables are only re-published when the frame or the position changes; section and cue lookups use the
cached annotations so nothing is fetched on the hot path.

## Limits

- The session API only exists while Designer runs a project; there is no authentication.
- Editors that drop out of the live sync cannot be detected through the API.
- Layer and section edits have no undo.
- Replacing a Director that has left the session works only through Designer's internal command; afterwards the
  understudy must be restarted to register as understudy again.
