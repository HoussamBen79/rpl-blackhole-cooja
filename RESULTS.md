# Verified results (run on this machine)

The blackhole attack was built, compiled, and **run headless in Cooja** on your machine.
Both the baseline and the attack simulations completed with `TEST OK`.

## Topology (5 nodes)

```
  node 5 (honest) ──┐
                    ▼
  [ROOT id 1] ◄── [id 2] ◄── node 3 (victim)
                    ▲    ◄── node 4 (victim)
                  id 2 = the relay for nodes 3 and 4
```

- In the **baseline**, node 2 is an honest sensor/relay.
- In the **attack**, node 2 runs the blackhole firmware (forges rank 256, drops forwarded packets).

## Packets the root actually received (120 s window)

| Source | Baseline (no attack) | With blackhole |
|--------|----------------------|----------------|
| Node 2 | 28 | 28 (its own traffic) |
| Node 3 (victim) | 28 | **0 — dropped** |
| Node 4 (victim) | 27 | **0 — dropped** |
| Node 5 (honest, direct path) | 29 | 29 |

## What the logs showed in the attack run

- Victims reparented to the attacker: `id:3 found parent: fe80::202:2:2:2` and
  `id:4 found parent: fe80::202:2:2:2` (node 2 = the attacker).
- Forged rank advertised by the attacker: repeated `multicast-DIO ... rank 256`,
  while the honest node 5 showed its true rank (277–286).
- The attacker dropped **85** forwarded packets (`BLACKHOLE: dropping forwarded packet`).
- The root never logged a single packet from node 3 or node 4.

## Raw evidence

Full Cooja logs are saved next to this file:

- `results/baseline.testlog` — the "before" run.
- `results/attack.testlog` — the "after" run.

Grep them yourself, e.g. inside the container:

```bash
grep "id:1 " /mnt/rpl/results/attack.testlog | grep "Received request"
grep "BLACKHOLE" /mnt/rpl/results/attack.testlog | wc -l
```
