# Live demo script — Blackhole attack (what to click, what to say)

Target length: **5–7 minutes**. Have Cooja open with the simulation loaded and paused
before you start talking.

The whole point of a blackhole is visible at the **root/server log**: before the attack
it receives from everyone; after, a whole region goes silent.

---

## Beat 1 — "Here is a healthy RPL network" (1 min)

**Do:** Show the network: a root (sink) and several sensors. Press **Start**, let it run
~30 s. Open **Mote output** (Tools → Mote output) and point at the server's
`Received request from ...` lines — one per sensor.

**Say:**
> "This is a low-power IoT network running RPL. One node is the border router — the root.
> The others are sensors sending data up to it. RPL has organised them into a tree where
> every node forwards through a parent toward the root. Right now the root hears from all
> of them."

---

## Beat 2 — "One node is malicious" (1 min)

**Do:** Point at the attacker node (the one built from `rpl-blackhole`). If you built the
network by hand, this is the node you added at the edge.

**Say:**
> "This node is identical hardware and app, but I changed two lines in its firmware. First
> it lies about its rank — it claims to be right next to the root, so its neighbours pick
> it as their parent. That is a sinkhole: it pulls traffic toward itself. Second, instead
> of forwarding that traffic, it drops it. That makes it a blackhole."

Optionally show the code slide (two `#ifdef BLACKHOLE_ATTACK` blocks).

---

## Beat 3 — "Watch a whole region go dark" (2 min)

**Do:** Filter the Mote output. Type `parent` to show neighbours reparenting to the
attacker; then type `Received` to show the server's incoming list; then `BLACKHOLE` to
show the attacker dropping.

**Say:**
> "The victims behind the attacker have switched to it as their parent. Their packets now
> reach the attacker — and stop there. Look at the server: it still hears the nodes with a
> direct path, and it even hears the attacker's own traffic, so nothing looks obviously
> broken. But the sensors behind the attacker have vanished from the log. Their data is
> gone, silently."

**Point at:**
- `found parent: <attacker address>` on the victim nodes.
- `BLACKHOLE: dropping forwarded packet` on the attacker.
- The server's `Received` list: missing the victim node IDs.

---

## Beat 4 — "Why this is dangerous" (1 min)

**Say:**
> "Nothing crashed, nothing flooded. A safety-critical sensor network can go partly deaf
> and look healthy. The attacker can also drop only *some* packets — selective forwarding —
> to stay under the radar, or eavesdrop on what it relays."

---

## Beat 5 — "How you defend against it" (1 min)

**Say:**
> "You attack both moves. Authenticate rank so a node can't fake being near the root —
> schemes like VeRA and TRAIL. Monitor end-to-end delivery so a subtree that stops
> delivering is noticed. And run an RPL intrusion-detection system such as SVELTE."

End. Return to the conclusion slide.

---

## If the live demo breaks mid-talk

Switch to the slides: the **before/after diagram** and the **code slide** carry the whole
story. Say "here is the captured result" and show your screenshots.

## Screenshots to capture NOW (insurance)

1. Baseline: server Mote output showing `Received` from all sensors.
2. Attacker present: victims' `found parent: <attacker>` lines.
3. Attacker's `BLACKHOLE: dropping forwarded packet` lines.
4. Server's `Received` list after the attack — missing the victim IDs.
