# L2 Attack Simulation — STP Root Bridge Takeover

**Layer:** 2 (Data Link) · **Attacker port:** `Access-SW-1B` (hostname `hq-acc1b`) `Ethernet1/1` · **VLAN:** 110 (Bank SOC / NOC) · **Devices involved:** `Distribution-1-L3` (`hq-dist1`), `Access-SW-1B` (`hq-acc1b`), `insider-1` (Kali), `SOC-L1-Analyst`

> **Short answer up front, since it's the main question:** yes, the attack works. `hq-dist1`'s own `show spanning-tree vlan 110` output shows the Root ID changing to the attacker's forged bridge and 15 recorded topology changes — that's the actual proof. The one ping test in this run (`SOC-L1-Analyst` → gateway, 0% loss) does **not** contradict that; it just wasn't measuring the part of the network that moved. Both points are explained in full below.

## 1. What this attack is

Spanning Tree Protocol (STP/RSTP) elects a single **root bridge** for each VLAN by comparing Bridge IDs (priority + MAC address) advertised in BPDUs — lowest Bridge ID wins. Nothing authenticates who gets to send a BPDU: any device on the segment can advertise an artificially low priority and simply **declare itself root**.

Yersinia's **"Claiming Root Role"** attack automates exactly this: it crafts BPDUs that match (or beat) the real root's priority, using a bridge MAC address that is numerically lower, so it wins the tie-break. Once the rest of the switches believe a new device is root, they recompute the entire spanning tree around it — blocking some links, unblocking others — which both hands the attacker influence over where traffic flows and causes a wave of STP reconvergence across the topology.

## 2. Before the attack — reverting to the vulnerable baseline, then confirming it

Since this port/switch may have been hardened in an earlier run, the first step undoes that so the attack has something real to defeat: root guard is removed from `hq-dist1`'s uplinks, its VLAN 110 priority is put back to the out-of-the-box default (32768), and BPDU Guard is removed from `hq-acc1b`'s `e1/1` (with a `shutdown` / `no shutdown` to clear the port's error state from any earlier test).

![Revert: root guard removed on dist1, priority reset to default; BPDU Guard removed on acc1b e1/1](images/stp-root-takeover/01-before-revert-config-both-switches.png)

With that done, both switches agree on the same, legitimate root — confirming the vulnerable baseline is real, not assumed:

![Before: dist1 — Root ID priority 28782, address aabb.cc00.7000 (not dist1 itself)](images/stp-root-takeover/02-before-dist1-spanning-tree-vlan110.png)
![Before: acc1b — same Root ID, e1/1 is a normal forwarding edge port](images/stp-root-takeover/03-before-acc1b-spanning-tree-vlan110.png)

```
hq-dist1#show spanning-tree vlan 110
Root ID    Priority 28782
           Address  aabb.cc00.7000     <- a legitimate device elsewhere in the topology, NOT dist1
Bridge ID  Priority 32878 (32768 + sys-id-ext 110)
           Address  aabb.cc00.6000     <- dist1's own ID — correctly NOT root
```

## 3. Running the attack

On `insider-1` (Kali): `sudo yersinia -G` → **STP** tab → **Launch attack** → **Claiming Root Role** → **OK**.

![Yersinia: STP tab, "Claiming Root Role" selected, about to launch](images/stp-root-takeover/04-yersinia-choose-claiming-root-role.png)

Within seconds, a brand-new RootId shows up in Yersinia's own STP table — `706E.AABBCC006F00` — advertised at the **same priority** as the real root (`706E` = 28782) but with a **numerically lower MAC** (`...6F00` < `...7000`), which is exactly how it wins the election on a tie:

![Yersinia: forged RootId 706E.AABBCC006F00 appears, count climbing](images/stp-root-takeover/05-yersinia-rogue-root-appears.png)

## 4. Attack result — root bridge hijacked, confirmed on the distribution switch

This is the actual proof the attack worked, straight from `hq-dist1` itself (not from the attacker's own tooling):

![After attack: dist1's Root ID is now aabb.cc00.6f00 — the forged bridge — Po1 flipped from Root to Alternate/Blocking](images/stp-root-takeover/06-after-attack-dist1-root-hijacked.png)

```
hq-dist1#show spanning-tree vlan 110
Root ID    Priority 28782
           Address  aabb.cc00.6f00     <- the attacker's forged bridge — dist1 now believes THIS is root
           Port     5 (Ethernet1/0)    <- dist1 now reaches "root" via the access layer, not the core
Interface   Role  Sts   ...
Et0/3       Desg  FWD        <- toward Access-SW-1A (unchanged)
Et1/0       Root  FWD        <- toward Access-SW-1B — NEW path to the (fake) root
Po1         Altn  BLK        <- toward the core/real root — now BLOCKED
```

`Po1` — the link toward the real root/core — going from `Root FWD` to `Altn BLK` is the single clearest line of evidence: the distribution switch has rerouted its entire view of the topology around a forged bridge that lives behind an insider's laptop on an access port.

Leaving the attack running and re-checking a few minutes later shows the forged-root BPDU count climbing continuously, and `hq-dist1`'s own detailed counters back that up independently:

![Yersinia: forged-root BPDU count now 119](images/stp-root-takeover/07-yersinia-rogue-root-count-growing-119.png)
![Yersinia: forged-root BPDU count now 551](images/stp-root-takeover/08-yersinia-rogue-root-count-growing-551.png)
![Yersinia: forged-root BPDU count now 820](images/stp-root-takeover/10-yersinia-rogue-root-count-growing-820.png)

![Graph: cumulative forged-root BPDUs climbing from 0 to 820 over ~21 minutes](images/stp-root-takeover/17-graph-rogue-root-bpdu-growth.png)

| Capture time | Forged-root BPDU count |
|---|---|
| 10:52:59 | 0 (attack not yet launched) |
| 10:53:41 | 18 |
| 10:56:13 | 119 |
| 11:07:03 | 551 |
| 11:13:48 | 820 |

Independently of Yersinia's own counters, `hq-dist1`'s **`show spanning-tree vlan 110 detail`** quantifies the real-world churn this caused on the switch itself:

![dist1 detail: 15 topology changes, multiple forwarding-state transitions per port](images/stp-root-takeover/09-after-attack-dist1-spanning-tree-detail-topology-changes.png)

```
Number of topology changes 15, last change occurred 00:13:39 ago, from Ethernet0/3
Port 4 (Et0/3): Number of transitions to forwarding state: 4
Port 5 (Et1/0): Number of transitions to forwarding state: 3
Port 65 (Po1):  Number of transitions to forwarding state: 6
```

**15 recorded topology changes and up to 6 forwarding-state transitions on a single port** — that is the switch's own, independent confirmation that the tree was repeatedly recalculated while this attack ran. This is the number to quote as "proof of disruption" in the write-up, rather than a syslog line (see the logging note below) or a specific host's ping.

## 5. Ping test — why `SOC-L1-Analyst` shows 0% loss, and what that does and doesn't mean

A continuous ping was left running from `SOC-L1-Analyst` to its gateway (`192.168.0.65`) through the whole attack:

![SOC-L1-Analyst: 1184 sent, 1184 received, 0% loss, max RTT 16ms](images/stp-root-takeover/11-soc-l1-analyst-continuous-ping-zero-loss.png)

```
Ping statistics for 192.168.0.65:
    Packets: Sent = 1184, Received = 1184, Lost = 0 (0% loss)
    Minimum = 1ms, Maximum = 16ms, Average = 3ms
```

This screenshot is accurate — there really was zero loss here — but **it does not mean the attack failed**, and it shouldn't be written up as if it does. Look again at the port-role table in Section 4: `SOC-L1-Analyst` sits behind `Access-SW-1A`, reached from `hq-dist1` over **`Et0/3`**, and `Et0/3`'s role **never changed** — it was `Desg FWD` before the attack and `Desg FWD` after. The only ports that changed role were `Et1/0` (new path to the fake root) and `Po1` (the old path to the real root, now blocked). `SOC-L1-Analyst`'s gateway (`192.168.0.65`) is local to `hq-dist1`, so its traffic never had to cross the part of the tree that was actually recalculated.

**The honest statement for the documentation is:** the root takeover is confirmed and measurable (Section 4), but this particular ping test was positioned on a branch of the tree the attack didn't touch, so it correctly shows no impact for that one host. It's evidence about *blast radius* (not every host suffers equally from a given STP event), not evidence that the attack didn't work. A ping that *would* be expected to show drops is one routed across `Po1` itself (e.g., a host whose traffic transits the core link that got blocked), which wasn't captured in this run — worth adding in a follow-up pass if the report needs that specific proof.

## 6. Logging — why `dist1`'s log has nothing, and where the real log evidence is

Two different logging checks were done in this run, and they tell two different (both correct) stories:

- **On `hq-dist1`**, after configuring root guard and a hardened priority, `show logging | include SPANTREE` came back **empty**:

  ![dist1: root guard + priority 4096 applied, then "show logging | include SPANTREE" returns nothing](images/stp-root-takeover/13-mitigation-dist1-rootguard-priority-no-spantree-log.png)

  This is expected, not a gap: root guard was configured on `dist1`'s **uplink ports** (`e0/0`, `e0/1`, which face the core), but the attacker's BPDUs never arrive on those interfaces — they come in via `acc1b`'s `e1/1` and reach `dist1` over `Et1/0` instead. Root guard on the wrong ports simply has nothing to block, so it logs nothing. This matches the instinct that there's "no STP log on dist1" — there genuinely isn't, for this attack path.

- **On `hq-acc1b`** — the switch whose port the attacker is actually plugged into — the log is not empty at all:

  ![acc1b: %SPANTREE-2-BLOCK_BPDUGUARD, port put in err-disable](images/stp-root-takeover/12-mitigation-acc1b-bpduguard-blocks-attack.png)

  ```
  %SPANTREE-2-BLOCK_BPDUGUARD: Received BPDU on port Et1/1 with BPDU Guard enabled. Disabling port.
  %PM-4-ERR_DISABLE: bpduguard error detected on Et1/1, putting Et1/1 in err-disable state
  %LINK-3-UPDOWN: Interface Ethernet1/1, changed state to down
  ```

  **This is the actual "STP log" to cite in the report** — it just lives on the access switch with BPDU Guard, not on the distribution switch with root guard. (One unrelated screenshot of `dist1`'s general `show logging` was taken during this run too; it contained only background `%SEC-6-IPACCESSLOGP` ACL-deny noise with zero STP content, so it isn't included here — it doesn't add anything to this write-up.)

## 7. Mitigation — defense in depth across both layers

```
! On hq-dist1 — protect the uplinks, and make sure the real device wins any future election
hq-dist1(config)#interface e0/0
hq-dist1(config-if)#spanning-tree guard root
hq-dist1(config-if)#interface e0/1
hq-dist1(config-if)#spanning-tree guard root
hq-dist1(config-if)#exit
hq-dist1(config)#spanning-tree vlan 110 priority 4096

! On hq-acc1b — the access-layer fix that actually stops THIS attack
hq-acc1b(config)#interface e1/1
hq-acc1b(config-if)#spanning-tree bpduguard enable
```

- **`spanning-tree guard root`** on `dist1`'s core-facing uplinks — defends a *different* attack path (someone attacking the uplinks directly); doesn't fire in this scenario, by design, since that's not where the rogue BPDUs arrive.
- **`spanning-tree vlan 110 priority 4096`** — makes `dist1` itself the preferred root by a wide margin, so a real misconfiguration elsewhere is far less likely to ever win an election against it.
- **`spanning-tree bpduguard enable`** on `acc1b`'s `e1/1` — the real fix for this attack: access ports facing end-user devices should never be sending or receiving BPDUs at all; the instant one arrives, the port is shut down.

## 8. Re-running the attack after mitigation — confirmed blocked

`e1/1` is immediately put into `err-disabled` state the moment the first forged BPDU is sent:

![acc1b: e1/1 status = err-disabled, "show logging | include SPANTREE" shows the BLOCK_BPDUGUARD line](images/stp-root-takeover/14-after-mitigation-acc1b-errdisabled-spantree-log.png)

```
hq-acc1b#show interface e1/1 status
Port    Name              Status       Vlan
Et1/1   Insider-PC-192.168 err-disabled  110
```

To re-test properly, Yersinia's own counters were cleared before relaunching the same "Claiming Root Role" attack a second time (this is just a stats reset for a clean comparison — **it is not itself evidence of anything blocking the attack**, only a "before" marker for the retry):

![Yersinia: stats cleared (Total 0, STP 0) immediately before relaunching the attack](images/stp-root-takeover/15-yersinia-stats-cleared-before-reattack.png)

The actual proof the retry was blocked is, again, on the switches:

```
hq-acc1b#show logging | include SPANTREE
*Dec 25 11:17:05.528: %SPANTREE-2-BLOCK_BPDUGUARD: Received BPDU on port Et1/1 ...
*Dec 25 11:20:27.094: %SPANTREE-2-BLOCK_BPDUGUARD: Received BPDU on port Et1/1 ...
```

Two separate hits — one per attack attempt — both resulting in the port going down immediately. And on `dist1`, the root bridge never moves this time:

![dist1 after mitigation: "This bridge is the root", priority 4206, every port Desg FWD, no blocking anywhere](images/stp-root-takeover/16-after-mitigation-dist1-remains-root.png)

```
hq-dist1#show spanning-tree vlan 110
Root ID    Priority 4206
           Address  aabb.cc00.6000
           This bridge is the root
Interface   Role  Sts
Et0/3       Desg  FWD
Et1/0       Desg  FWD
Po1         Desg  FWD        <- no longer blocked — topology is fully stable
```

Every port is `Desg FWD`, nothing is blocking, and `dist1` is explicitly confirmed as root — the opposite of the hijacked state in Section 4.

## 9. Summary — what I tested and what it proves

| Step | Evidence | Confirms |
|---|---|---|
| Baseline | `show spanning-tree vlan 110` on dist1 + acc1b | Legitimate root elsewhere, normal edge port |
| Attack | Yersinia "Claiming Root Role" | Attacker can forge a winning Bridge ID with no authentication |
| **Impact — the attack works** | dist1 Root ID → `aabb.cc00.6f00`; `Po1` Root→Blocking; **15 topology changes** logged on dist1 itself | Root bridge hijacked and independently confirmed on the victim switch, not just the attacker's tool |
| Ping test (one host) | `SOC-L1-Analyst` → gateway: 0% loss | Correct result for *this* host — its path (`Et0/3`) never changed role; not proof the attack failed |
| Logging | dist1: no SPANTREE lines (root guard on the wrong ports for this path) · acc1b: `%SPANTREE-2-BLOCK_BPDUGUARD` present | The real log evidence lives on the access switch with BPDU Guard, not the distribution switch with root guard |
| Mitigation | Root guard + priority 4096 on dist1, BPDU Guard on acc1b `e1/1` | Defense in depth across both layers |
| Re-test | `e1/1` err-disabled instantly (×2 attempts); dist1 stays root at priority 4206, zero blocked ports | Attack reliably blocked at the edge before it can reach the distribution layer at all |

## Appendix — images used in this document

All 17 images live in `images/stp-root-takeover/` next to this file:

| File | Shows |
|---|---|
| `01-before-revert-config-both-switches.png` | Reverting root guard / priority / BPDU Guard back to the vulnerable baseline |
| `02-before-dist1-spanning-tree-vlan110.png` | Baseline — dist1 sees the legitimate root |
| `03-before-acc1b-spanning-tree-vlan110.png` | Baseline — acc1b sees the same legitimate root, e1/1 is a normal edge port |
| `04-yersinia-choose-claiming-root-role.png` | Launching the "Claiming Root Role" attack |
| `05-yersinia-rogue-root-appears.png` | Forged RootId `...6f00` appears in Yersinia's STP table |
| `06-after-attack-dist1-root-hijacked.png` | **Dist1 itself confirms the hijack** — Root ID changed, Po1 blocked |
| `07-yersinia-rogue-root-count-growing-119.png` | Forged-root BPDU count growing (119) |
| `08-yersinia-rogue-root-count-growing-551.png` | Forged-root BPDU count growing (551) |
| `09-after-attack-dist1-spanning-tree-detail-topology-changes.png` | **15 topology changes** recorded on dist1 — quantified disruption |
| `10-yersinia-rogue-root-count-growing-820.png` | Forged-root BPDU count growing (820) |
| `11-soc-l1-analyst-continuous-ping-zero-loss.png` | Continuous ping, 0% loss — explained in Section 5 |
| `12-mitigation-acc1b-bpduguard-blocks-attack.png` | BPDU Guard trips on acc1b, port goes down |
| `13-mitigation-dist1-rootguard-priority-no-spantree-log.png` | Root guard + priority 4096 applied on dist1; empty SPANTREE log (expected — explained in Section 6) |
| `14-after-mitigation-acc1b-errdisabled-spantree-log.png` | e1/1 err-disabled; the real SPANTREE log evidence |
| `15-yersinia-stats-cleared-before-reattack.png` | Counters cleared before the re-attack (a reset marker, not proof on its own) |
| `16-after-mitigation-dist1-remains-root.png` | **Dist1 stays root**, every port forwarding — attack fully blocked |
| `17-graph-rogue-root-bpdu-growth.png` | Graph: forged-root BPDU count climbing during the unmitigated attack |

**Excluded:** one screenshot of `dist1`'s general `show logging` output was taken during this run but contained only unrelated `%SEC-6-IPACCESSLOGP`/`IPACCESSLOGRP` ACL-deny noise (background NetBIOS/mDNS/IGMP traffic from `192.168.0.68`) — zero STP content, so it added nothing to this write-up and isn't included.
