# RPL Blackhole Attack in Cooja

A Master 2 cybersecurity project that builds a small IoT network running **RPL** (the IPv6
Routing Protocol for Low-power and Lossy Networks) in the **Cooja / Contiki-NG** simulator,
then implements and measures a **blackhole attack** against it.

The attack is deliberately minimal — **two lines** in the RPL firmware, behind one compile
flag — and the impact is measured with a clean before/after comparison.

> **One line:** a malicious node forges a low RPL *rank* so its neighbours pick it as their
> parent (a *sinkhole*), then silently **drops** every packet it is asked to forward (a
> *blackhole*). A whole region of the network goes dark while the node still looks healthy.

## Result (measured)

Five-node topology: a root, an attacker one hop from the root, two victims that can only
reach the root *through* the attacker, and one honest node with a direct path. Packets the
root received over a 120 s window:

| Source node | Baseline (no attack) | With blackhole |
|-------------|----------------------|----------------|
| Node 2 (attacker) | 28 | 28 (its own traffic) |
| Node 3 (victim) | 28 | **0 — dropped** |
| Node 4 (victim) | 27 | **0 — dropped** |
| Node 5 (honest, direct) | 29 | 29 |

The two nodes behind the attacker go from full delivery to **zero**. Raw Cooja logs are in
[`results/`](results/) and the full write-up is in [`RESULTS.md`](RESULTS.md).

## How the attack works

RPL nodes advertise a **rank** (roughly their distance to the root) in **DIO** control
messages, and neighbours pick the lowest-rank node as their parent. **Standard RPL never
verifies the advertised rank.** Two edits exploit that, both guarded by `#ifdef BLACKHOLE_ATTACK`:

1. **Attract** — `os/net/routing/rpl-lite/rpl-icmp6.c`: the outgoing DIO advertises a forged
   rank of `256` (root-level) instead of the node's real rank.
2. **Drop** — `os/net/ipv6/uip6.c`: in the IPv6 forwarding path, the node does `goto drop`
   instead of relaying packets destined for others. Its own traffic still flows, so it looks
   like a normal node.

Only the attacker is compiled with `-DBLACKHOLE_ATTACK=1`; honest nodes are untouched. The
exact edits are in [`attack/manual-patch.md`](attack/manual-patch.md), applied automatically
by [`attack/setup-attack.sh`](attack/setup-attack.sh).

## Repository structure

```
attack/
  setup-attack.sh      One command: applies both edits + creates the attacker example
  manual-patch.md      The exact edits, to apply by hand
cooja/
  rpl-baseline.csc     "Before": node 2 is an honest relay
  rpl-blackhole.csc    "After":  node 2 is the attacker
results/
  baseline.testlog     Raw Cooja log of the baseline run
  attack.testlog       Raw Cooja log of the attack run
RESULTS.md             The measured before/after, explained
RUNBOOK.md             Step-by-step to run the live Cooja demo
DEMO-SCRIPT.md         What to click and say during a presentation
RPL-Blackhole-Talk.pdf Speaker script (PDF)
RPL Security — Blackhole Attack in Cooja.pptx   The slide deck
```

## Reproduce it (Docker)

```bash
# 1. Contiki-NG + Cooja
docker pull contiker/contiki-ng
docker run -it --name rpl -v "$PWD:/mnt/rpl" contiker/contiki-ng bash

# inside the container:
git clone https://github.com/contiki-ng/contiki-ng.git ~/contiki-ng
cd ~/contiki-ng && git submodule update --init --recursive -- tools/cooja

# 2. apply the attack (this repo is mounted at /mnt/rpl)
bash /mnt/rpl/attack/setup-attack.sh
cp /mnt/rpl/cooja/*.csc ~/contiki-ng/examples/rpl-blackhole/

# 3. run headless and read the result
cd ~/contiki-ng/tools/cooja
./gradlew run --args='--no-gui ../../examples/rpl-blackhole/rpl-blackhole.csc'
grep 'id:1 ' COOJA.testlog | grep Received   # who the root still hears
```

For the Cooja GUI, run Cooja with an X server (e.g. VcXsrv on Windows, `-e DISPLAY=...`),
open a `.csc`, and watch `Tools → Mote output`. See [`RUNBOOK.md`](RUNBOOK.md).

## Defenses

This project demonstrates and measures the **attack**; defenses are discussed, not
implemented. The main countermeasures are rank authentication (**VeRA**, **TRAIL**),
end-to-end delivery monitoring, and RPL intrusion detection (**SVELTE**).

## References

- RFC 6550 — RPL: IPv6 Routing Protocol for Low-Power and Lossy Networks
- L. Wallgren, S. Raza, T. Voigt — *Routing Attacks and Countermeasures in the RPL-based IoT*
- S. Raza et al. — *SVELTE: Real-time intrusion detection in the Internet of Things*
- Contiki-NG & Cooja — https://docs.contiki-ng.org

---

*Educational project for a Master 2 cybersecurity course. The attack runs only inside a
simulator.*
