# Machines and failover

## Health per machine

Every machine of the session (Director, actors, understudies) is read from the session's health and notification
endpoints every 10 s and published as `m_<machine>_…` variables: role, worst state, problems (states that are not
ready), render fps, dropped frames, number of notifications, unacknowledged alerts and their count.

The feedback **Machine alert** turns true on dropped frames, non-ready states or notifications. The machine tiles
use it: a red tile means something happened. Pressing the tile runs **Machine: acknowledge alerts**, which clears
the indication until something new happens (a new dropped frame, a new state, a new notification). _Acknowledge
all alerts_ does it for every machine.

`dropped_frames` sums the dropped frames of all machines; the feedback _Dropped frames_ triggers above a threshold.

## Director and backup host

Configure the understudy of the Director as **Understudy / backup Director**. The module probes both hosts every
few seconds and shows their roles (`primary_state`, `backup_state`: director, understudy, actor, online, offline).

With **Follow the Director automatically** the module keeps the commands and the live data on whichever machine
currently is the Director:

1. The Director goes away (Live Update closes, REST answers 502) → about ten seconds later the module switches to
   the backup host and keeps running from there.
2. The Director returns and reports itself as Director → the module switches back.

_Connection: use host_ (Director / backup / editor / toggle) selects a host by hand; the tiles _Director host_ and
_Backup host_ show the roles and switch on press.

## Failover replace and restore

Designer's failover lets an understudy take over a failed machine. The module offers one tile per understudy pair,
named after the machine being replaced – "Failover replace DIRECTOR by UNDERSTUDY" and "Failover restore DIRECTOR" –
because Designer's API wants the machine that is replaced, not the understudy.

What happens on press:

1. The request is sent to **every configured host** (Director, backup, editor) at once, so it still lands when the
   Director is already unreachable. The tile succeeds when one host accepts; every answer is logged with Designer's
   own detail text.
2. If no host accepts – Designer refuses to replace a machine that "has already left the session" – the module runs
   Designer's **internal replace / restore command** on the backup host, the same command behind the buttons in
   the d3Net manager. This is the only way to replace a Director that has already gone.

Verified on r34 with the Director shut down: the understudy took over through the internal command, and
_Failover restore_ gave the Director its role back when it returned.

**After a replace:** a replaced understudy keeps the Director role and drops out of the live sync. Once the Director
is back and restored, restart Designer on the understudy and check in the Director's d3Net manager that the
understudy is listed with the role Understudy again – only then do the pair tiles and the backup state reappear.

_Failover: apply default matrix routing_ sends the session's default routing to the matrix.
