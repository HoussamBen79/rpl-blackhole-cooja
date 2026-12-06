# Presentation runbook — the live Cooja demo

## A. If your Cooja window is still open
Just use it. Jump to section C (the clicks). Don't close it.

## B. Fresh launch (if you closed it)

1. Make sure your **X server (XLaunch / VcXsrv)** is running.
2. In **PowerShell**:

   ```powershell
   docker run -it --rm -e DISPLAY=host.docker.internal:0.0 -v "C:\Users\XPS\Desktop\RPL:/mnt/rpl" rpl-blackhole:ready bash
   ```
3. Inside the container shell that opens:

   ```bash
   cd ~/contiki-ng/tools/cooja && ./gradlew run
   ```
   (First launch takes ~1 minute while Cooja starts. The window then appears.)

## C. In the Cooja window — the demo

1. **File → Open simulation** → `/home/user/contiki-ng/examples/rpl-blackhole/rpl-blackhole.csc`.
2. **Tools → Network** → in that window's **View** menu tick **Mote IDs**, **Mote type**,
   **Radio traffic**. You now see 5 nodes. **Node 2 is the attacker** (different color),
   sitting between the root (1) and the victims (3, 4). Node 5 is honest.
3. **Tools → Mote output** → gives a log with a **filter box** at the bottom.
4. Press **Start** (top-left). Set speed to **1X** or **2X** so it's watchable.
5. In the Mote output filter box, type each of these in turn and narrate:
   - `parent`  → nodes 3 and 4 log `found parent: fe80::202:2:2:2` (they chose the attacker).
   - `rank`    → node 2 advertises `rank 256` (the forged low rank).
   - `BLACKHOLE` → node 2 logs `dropping forwarded packet` (the attack firing).
   - `Received` → the root hears from node 5 and node 2, **never 3 or 4**.

## D. Before/after (optional, strong)

- **File → Open simulation** → `rpl-baseline.csc` → **Start**. Filter `Received`: the root
  now hears from **all** nodes (2, 3, 4, 5). That is the healthy network.
- Reopen `rpl-blackhole.csc` and repeat → nodes 3 and 4 vanish. That contrast is the result.

## One-line summary to say
"Node 2 lies about its rank to become the parent of nodes 3 and 4, then drops their
packets. The root stops hearing from them — in numbers, ~28 packets each down to zero."
