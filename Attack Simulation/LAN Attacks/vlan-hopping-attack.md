# L2 Attack Simulation — VLAN Hopping via DTP (Dynamic Trunking Protocol)

**Layer:** 2 (Data Link) · **Target switch:** `Access-SW-1B` (hostname `hq-acc1b`) · **Attacker port:** `Ethernet1/1` · **Native/target VLAN:** 110 (Bank SOC / NOC)

## 1. What this attack is

Cisco switches can automatically negotiate whether a port should become an **802.1Q trunk** (carrying every VLAN) using **DTP (Dynamic Trunking Protocol)**. If a port's admin mode is left as `dynamic desirable` or `dynamic auto` instead of a hard-coded `access`, it will happily negotiate into a trunk with anything that speaks DTP back to it — including an attacker's laptop.

**VLAN hopping via DTP** means plugging into exactly this kind of port and sending forged DTP "desirable" frames (the Kali tool `yersinia` automates this) until the switch agrees to trunk. Once that port becomes a trunk, it carries **every VLAN allowed on the trunk** — not just the one the attacker's host was originally assigned to. A single access port is turned into a window onto the whole Layer 2 network, which is a direct violation of VLAN segmentation (e.g. an "IT" user instantly gaining raw access to the bank SOC/NOC VLAN's traffic, or vice versa).

## 2. Before the attack — port is access, but still negotiable

```
hq-acc1b#show interface e1/1 switchport
Administrative Mode: dynamic desirable
Operational Mode: static access
Access Mode VLAN: 110 (SOC-NOC)
Negotiation of Trunking: On
```

![Before: Administrative Mode dynamic desirable, Operational Mode static access](images/vlan-hopping/01-before-switchport-static-access.png)

This is the vulnerable starting point: the port is *currently* behaving as access, but `Administrative Mode: dynamic desirable` and `Negotiation of Trunking: On` mean it is still willing to become a trunk the moment something sends it the right DTP frames — it just hasn't been asked yet.

## 3. Running the attack

On `insider-1` (Kali), open **Yersinia** in GUI mode and target DTP:

```bash
sudo yersinia -G
```

`yersinia -G` → **DTP** tab → the switch (`Access-SW-1B`) is already visible as a DTP neighbor in `03 ACCESS/DESIRABLE` state — confirming it's negotiable before any attack frame is even sent:

![Yersinia DTP tab: neighbor discovered in ACCESS/DESIRABLE, about to launch attack](images/vlan-hopping/02-yersinia-dtp-neighbor-before-launch.png)

**Launch attack** → **enabling trunking**:

![Choose protocol attack: DTP → "enabling trunking" selected](images/vlan-hopping/03-yersinia-choose-attack-enabling-trunking.png)

Within seconds the neighbor's negotiated status flips to `83 TRUNK/DESIRABLE` — the switch has agreed to trunk with the attacker:

![Yersinia: neighbor status now TRUNK/DESIRABLE](images/vlan-hopping/04-yersinia-trunk-negotiated.png)
![Yersinia: TRUNK/DESIRABLE confirmed, packet detail pane](images/vlan-hopping/05-yersinia-trunk-confirmed-detail.png)

## 4. Attack result (before any mitigation) — port is now a trunk

Checked directly on the switch:

```
hq-acc1b#show interface e1/1 switchport
Administrative Mode: dynamic desirable
Operational Mode: trunk          <-- was "static access" before
Operational Trunking Encapsulation: dot1q
```

![After attack: Operational Mode now "trunk"](images/vlan-hopping/06-after-attack-switchport-operational-trunk.png)

```
hq-acc1b#show interface trunk
Port    Mode        Encapsulation  Status     Native vlan
Et1/1   desirable   n-802.1q       trunking   1

Port    Vlans allowed on trunk
Et1/1   1-4094

Port    Vlans allowed and active in management domain
Et1/1   1,90,100,110
```

![After attack: show interface trunk — Et1/1 trunking, VLANs 1-4094 allowed](images/vlan-hopping/07-after-attack-show-interface-trunk.png)
![Same output, zoomed on the Et1/1 trunk row](images/vlan-hopping/08-after-attack-show-interface-trunk-zoom.png)

**What this means in practice (what I tested):** `insider-1`'s port, which was only ever supposed to carry VLAN 110, is now trunking **every VLAN in the management domain (1, 90, 100, 110)** with all 4094 VLANs technically allowed. From here the practical next step (not re-demonstrated in these screenshots, but the direct consequence) is for the attacker to add an 802.1Q sub-interface on its own NIC and talk to hosts in VLAN 100 (`IT-PC-1`–`4`) directly — something that was completely unreachable from an access port a moment earlier.

As confirmation that real tagged traffic is now flowing across the negotiated trunk, I screenshotted Yersinia's own packet counters for `802.1Q` (tagged frames) and `DTP` (negotiation frames) **at several points while the attack was running**, and both counters are visibly climbing from one screenshot to the next:

![Yersinia stats: 802.1Q packet count rising (317) as tagged traffic crosses the trunk](images/vlan-hopping/09-yersinia-8021q-traffic-crossing-trunk.png)
![Yersinia stats: 802.1Q count continuing to climb (602)](images/vlan-hopping/10-yersinia-8021q-traffic-growing.png)

| Capture time | 802.1Q frames | DTP frames | State |
|---|---|---|---|
| 04:02:33 | 0 | 2 | before attack launched |
| 04:03:35 | 0 | 9 | attack just launched, no trunk yet |
| 04:04:02 | 35 | 11 | trunk just negotiated |
| 04:06:06 | 317 | 19 | trunk up, tagged traffic flowing |
| 04:08:09 | 602 | 27 | still climbing |
| **04:09:33** | — | — | **mitigation applied (`switchport mode access` + `nonegotiate`)** |
| 04:09:44 | 738 | 33 | last tagged frame ever counted |
| 04:11:50 | 738 | 37 | re-attack attempted — 802.1Q unchanged |
| 04:12:27 | 738 | 38 | re-attack attempted again — 802.1Q unchanged |

### Graph — the same numbers, plotted

The table above is clearer as a graph: plot both counters against capture time, with the moment mitigation was applied marked as a vertical line.

![Graph: 802.1Q and DTP frame counts over time, flat-lining at the mitigation marker](images/vlan-hopping/17-graph-dtp-8021q-over-time.png)

Two things to read off this graph, and they are **not quite the same claim**, which is worth being precise about for the write-up:

- **802.1Q (tagged, cross-VLAN traffic) goes perfectly flat at 738 the instant mitigation is applied**, and stays exactly there through two further re-attack attempts. This is the real, meaningful result: no additional tagged frame ever crosses that port again.
- **DTP keeps ticking up slowly even after mitigation (33 → 37 → 38)** — this is *not* the attack succeeding; it's simply Yersinia continuing to send DTP "enabling trunking" frames on every re-attack attempt and the switch's `ACCESS/OFF` replies being counted too. The port never renegotiates a trunk in response, as the 802.1Q line (and the `show interface trunk` / `show interface e1/1 switchport` output above) confirms. In other words: the attacker can keep knocking, the counter keeps counting the knocks — but the door stays shut.

## 5. Mitigation — hard-code access mode and disable DTP

```
hq-acc1b#conf t
hq-acc1b(config)#interface e1/1
hq-acc1b(config-if)#switchport mode access
hq-acc1b(config-if)#switchport nonegotiate
```

![Mitigation commands being entered on the switch](images/vlan-hopping/11-mitigation-config-access-nonegotiate.png)

- `switchport mode access` — removes the `dynamic desirable` admin state entirely; the port can no longer become a trunk no matter what it's sent.
- `switchport nonegotiate` — turns DTP off on the port altogether, so it won't even listen for or respond to DTP frames.

## 6. Re-running the attack after mitigation — confirmed blocked

Re-launching the same Yersinia "enabling trunking" attack now produces a **new, different** DTP neighbor status — the switch responds, but tells the attacker trunking is off:

![Yersinia: new neighbor entry — 02 ACCESS/OFF](images/vlan-hopping/12-yersinia-dtp-access-off-after-mitigation.png)

```
Neighbor-ID        Status
AABBCC00B011       02 ACCESS/OFF
```

Checked on the switch directly — `e1/1` has vanished from the trunk list entirely (only the two legitimate uplinks `Et0/0`/`Et0/1` remain):

```
hq-acc1b#show interface trunk
Port    Mode  Encapsulation  Status      Native vlan
Et0/0   on    802.1q         trunking    1
Et0/1   on    802.1q         trunking    1
```

![After mitigation: show interface trunk — Et1/1 no longer listed](images/vlan-hopping/13-after-mitigation-show-interface-trunk.png)

```
hq-acc1b#show interface e1/1 switchport
Administrative Mode: static access
Operational Mode: static access
Negotiation of Trunking: Off
```

![After mitigation: static access confirmed, Negotiation of Trunking: Off](images/vlan-hopping/14-after-mitigation-switchport-static-access.png)

A second attack attempt a few minutes later produces the identical `ACCESS/OFF` result — the block is stable, not a one-off:

![Re-attack: still ACCESS/OFF](images/vlan-hopping/15-reattack-still-access-off.png)
![Re-attack detail: ACCESS/OFF, type 802.1Q/NEGOTIATED](images/vlan-hopping/16-reattack-detail-access-off-negotiated.png)

## 7. Summary — what I tested and what it proves

| Step | Evidence | Confirms |
|---|---|---|
| Baseline | `show interface e1/1 switchport` — admin `dynamic desirable`, operational `static access` | Port is live as access, but still negotiable |
| Attack | Yersinia DTP "enabling trunking" | Attacker can force a port to negotiate |
| Impact | Neighbor status → `TRUNK/DESIRABLE`; `show interface trunk` lists `Et1/1` carrying VLANs 1,90,100,110 | A single access port became a full trunk exposing every VLAN |
| Mitigation | `switchport mode access` + `switchport nonegotiate` on `e1/1` | Hard-locks the port to access and disables DTP entirely |
| Re-test | Yersinia reports `ACCESS/OFF`; `e1/1` absent from `show interface trunk`; repeated on a second attempt | Attack is reliably blocked — the port can no longer be negotiated into a trunk under any circumstance |
| Packet counters over time | 802.1Q: 0 → 738, then flat after mitigation · DTP: 2 → 38, still inching up (re-attack probes) | Tagged cross-VLAN traffic stops dead the moment mitigation lands, even though the attacker keeps trying |

## Appendix — images used in this document

All 17 images live in `images/vlan-hopping/` next to this file (open the folder, not just this `.md`, for the inline previews to resolve):

| File | Shows |
|---|---|
| `01-before-switchport-static-access.png` | Baseline — admin `dynamic desirable`, operational `static access` |
| `02-yersinia-dtp-neighbor-before-launch.png` | Yersinia DTP tab — neighbor already `ACCESS/DESIRABLE`, about to launch |
| `03-yersinia-choose-attack-enabling-trunking.png` | Choosing the "enabling trunking" DTP attack |
| `04-yersinia-trunk-negotiated.png` | Neighbor status flips to `TRUNK/DESIRABLE` |
| `05-yersinia-trunk-confirmed-detail.png` | Same result, packet-detail pane |
| `06-after-attack-switchport-operational-trunk.png` | Switch confirms `Operational Mode: trunk` |
| `07-after-attack-show-interface-trunk.png` | `show interface trunk` — Et1/1 trunking, VLANs 1-4094 allowed |
| `08-after-attack-show-interface-trunk-zoom.png` | Same output, zoomed on the Et1/1 row |
| `09-yersinia-8021q-traffic-crossing-trunk.png` | Yersinia stats — 802.1Q count rising (317) |
| `10-yersinia-8021q-traffic-growing.png` | 802.1Q count still climbing (602) |
| `11-mitigation-config-access-nonegotiate.png` | Mitigation commands entered on the switch |
| `12-yersinia-dtp-access-off-after-mitigation.png` | New neighbor status — `ACCESS/OFF` |
| `13-after-mitigation-show-interface-trunk.png` | `show interface trunk` — Et1/1 no longer listed |
| `14-after-mitigation-switchport-static-access.png` | Static access confirmed, `Negotiation of Trunking: Off` |
| `15-reattack-still-access-off.png` | Second attack attempt — still `ACCESS/OFF` |
| `16-reattack-detail-access-off-negotiated.png` | Detail view confirming the block holds |
| `17-graph-dtp-8021q-over-time.png` | Graph: 802.1Q vs. DTP frame counts over time, flat-lining at the mitigation marker |
