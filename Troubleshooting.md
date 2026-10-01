# Troubleshooting

## The module is not in Companion's module list

It has not been added to the official module list yet. Until then, install it through Companion's developer
modules folder or import the package from the
[latest release](https://github.com/Light-Art-Studios-GmbH/companion-module-disguise-session/releases/latest)
(Modules → Import module package). Tested with Companion on macOS, Linux and Windows.

## Connection stays red

The session API only answers while Designer is running a project on the Director. Open
`http://<director>/api/session/status/project` in a browser on the Companion machine; if that does not answer, check
the address, the HTTP port and the network.

## Large responses time out (MTU)

**Symptom:** the connection stays in "connection failure" with a timeout on `/transport/transports` or
`/transport/tracks`, while `http://<director>/api/session/status/project` answers immediately. The module reports
"Director reachable, large responses time out – check MTU". The bigger the project (many transports, long set
lists, many tracks), the more likely it shows.

**Cause and test:** the module reaches the Director, but larger answers never arrive. Small responses (project, session status) fit
into one network packet; the transport and track lists do not. If the network path cannot carry packets of the
configured MTU size, exactly these larger responses are lost – it looks like a hanging API, but it is an MTU
problem. Test it from the Companion machine with a ping that must not be fragmented:

```
macOS:    ping -D -s 1472 <director-ip>
Linux:    ping -M do -s 1472 <director-ip>
Windows:  ping -f -l 1472 <director-ip>
```

1472 bytes of payload make a full 1500-byte packet. If this ping fails while a smaller one (for example 1400)
works, the path does not carry the MTU your interface is set to. Set the MTU consistently on all devices in the
path – Companion machine, switches, Director. Enabling jumbo frames along the whole path can help as well;
otherwise lower the MTU on the Companion machine's interface until the ping passes.

**Typical situations:** interfaces or switches configured for jumbo frames on one side only, tunnels or tagged
networks that reduce the usable packet size, and mixed MTU settings between the Companion machine and the
Director. Either enable the larger MTU (jumbo frames) everywhere along the path, or lower the MTU of the Companion
machine's interface to the largest size that passes the ping test (payload + 28 bytes).

## After a Designer restart

The module reconnects on its own as soon as Designer answers again (usually within a second of the project being
loaded) and re-reads the session. Until the playhead arrives, section jumps use Designer's own next / previous
section, and the edit tools that write at the playhead (new layer, paste, fade here, tags, notes, split / merge,
crossfade, insert time) report "no live playhead … try again" instead of writing at a wrong position. Note that
Designer usually starts the transports at the beginning of the track after a restart. Fixed in 1.2.1 – earlier
versions could stay disconnected after a restart and jump from an old position.

## Variables do not move

The Live Update websocket is blocked or the address belongs to an Actor. The Companion log shows "Live Update
connected" when it works.

## Failover tiles are missing

The Director lists no understudy targets. After a replace, restart the understudy and check its role in the
Director's d3Net manager (see [Machines and failover](Machines-and-Failover)).
