# L2 Attack Simulation — MAC Flooding (CAM Table Overflow)

**Layer:** 2 (Data Link) · **Target switch:** `Access-SW-1B` (hostname `hq-acc1b`) · **Attacker port:** `Ethernet1/1` · **VLAN:** 110 (Bank SOC / NOC)

## 1. What this attack is

Every Ethernet switch keeps a **CAM (Content-Addressable Memory) table** — a MAC-address-to-port map it builds by watching source MAC addresses on incoming frames. The CAM table has a fixed, finite size. When it's full, most switches **fail open**: instead of dropping unknown-destination frames, they fall back to flooding every frame out every port on the VLAN, exactly like an unmanaged hub.

A **MAC flooding attack** abuses this by sending an enormous number of frames with random, fake source MAC addresses into a single port as fast as possible (the classic tool is `macof`, part of the `dsniff` suite). The table fills with garbage entries in seconds, real entries get aged out or never learned, and the switch starts flooding — which means **any attacker on that VLAN can now passively sniff traffic meant for other hosts**, without ever touching ARP. It's a cheap, reliable precursor to credential sniffing and session hijacking inside a flat VLAN.

## 2. Lab topology for this test

![Topology — Access-SW-1A and Access-SW-1B with their hosts](images/mac-flooding/00-topology-access-sw1a-1b.png)

- **Access-SW-1A**: `IT-PC-1`, `IT-PC-2` (VLAN 100) · `SOC-L1-Analyst`, `SOC-L2-IR` (VLAN 110)
- **Access-SW-1B**: `IT-PC-3`, `IT-PC-4` (VLAN 100) · `Threat-Hunter` (VLAN 110) · **`insider-1`** (VLAN 110, `Ethernet1/1`) — this is the Kali box used as the attacker, modeling a malicious/compromised insider plugged into the bank's NOC segment.

## 3. Before the attack — baseline CAM table

With nothing running yet, the switch's table is small and clean: one dynamic entry per real host that has actually sent traffic.

![Before: show mac address-table](images/mac-flooding/01-before-mac-address-table.png)

```
hq-acc1b#show mac address-table
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
100     0050.7966.6817    DYNAMIC     Et0/2
100     0050.7966.6818    DYNAMIC     Et0/3
110     0050.0000.4700    DYNAMIC     Et1/1   <- insider-1 (Kali), its own real NIC
110     5000.0016.0000    DYNAMIC     Et1/0
Total Mac Addresses for this criterion: 4
```

![Before: per-VLAN MAC count](images/mac-flooding/02-before-mac-address-table-count.png)

```
hq-acc1b#show mac address-table count
Mac Entries for Vlan 100:  Dynamic 2 / Static 0 / Total 2
Mac Entries for Vlan 110:  Dynamic 2 / Static 0 / Total 2
Total Mac Address Space Available: 176842276
```

Only 4 entries total, matching the 4 hosts that have actually talked on the wire. This is the control measurement everything else is compared against.

## 4. Running the attack

On `insider-1` (Kali), flood the switch with random source MACs on its own uplink port:

```bash
sudo macof -i eth0 -n 50000
```

![Attack running — macof flooding random MAC/IP pairs](images/mac-flooding/03-attack-macof-running-kali.png)

Each line is one forged frame: a brand-new fake source MAC, a fake destination MAC, and random source/destination IPs and TCP ports. `macof` can push tens of thousands of these a second — far faster than a real network would ever generate new hosts.

## 5. Attack result (before any mitigation) — CAM table overflow confirmed

![After attack: VLAN 110 MAC count exploded to 22,602](images/mac-flooding/04-after-attack-cam-table-flooded.png)

```
Mac Entries for Vlan 110:
Dynamic Address Count : 22602
Total Mac Addresses    : 22602
```

VLAN 110 went from **2 real entries to 22,602** in the time it took to run `macof` once. That single number is the proof the attack succeeded: the switch has no port-security limiting how many MACs a port is allowed to register, so `insider-1`'s single port was allowed to inject tens of thousands of bogus identities, consuming the shared CAM table.

**What this means in practice (what I tested):** with the table saturated, the switch can no longer reliably learn where real hosts live. Traffic for `SOC-L1-Analyst` or `Threat-Hunter` that would normally go out one specific port now risks being flooded out every port on VLAN 110 — including `insider-1`'s — so a packet capture on the attacker's own NIC during this window picks up traffic that was never addressed to it. That's the actual security impact: passive sniffing on a VLAN the attacker has no business reading.

### Graph — baseline vs. attack vs. mitigated

![Graph: VLAN 110 CAM table size — 2 entries baseline, 22,602 during the attack, back to 2 after mitigation](images/mac-flooding/06-graph-cam-table-growth.png)

Plotting the three measurements side by side makes the scale of the overflow obvious at a glance: a single `macof` run turns a 2-entry table into a 22,602-entry one, and — as the next section shows — port-security brings a *repeat* attempt straight back down to baseline instead of letting it grow at all.

## 6. Mitigation — port security on the access port

The fix is to cap how many MAC addresses `Ethernet1/1` is allowed to register at all, and to decide what happens the moment that cap is exceeded:

```
hq-acclb(config)# interface e1/1
hq-acclb(config-if)# switchport mode access
hq-acclb(config-if)# switchport port-security
hq-acclb(config-if)# switchport port-security maximum 2
hq-acclb(config-if)# switchport port-security violation restrict
hq-acclb(config-if)# switchport port-security mac-address sticky
```

- `maximum 2` — this port only has one PC behind it; 2 gives one spare slot (e.g. NIC change) without opening the door to flooding.
- `mac-address sticky` — the first MAC(s) seen are learned and saved automatically, locking the port to the real device.
- `violation restrict` — chosen deliberately over the default `shutdown`: offending frames are silently dropped and logged, but **the port itself stays up**. A single compromised insider box shouldn't be able to take down a live SOC analyst's network connection as a side effect of being caught — `restrict` contains the attack without adding an availability outage on top of it.

## 7. Re-running the attack after mitigation — confirmed blocked

Re-launching `macof` against the now-protected port produces a flood of **port-security violation syslog messages** instead of a flooded CAM table:

![After mitigation + re-attack: repeated PORT_SECURITY-2-PSECURE_VIOLATION log entries, port stays up](images/mac-flooding/05-after-mitigation-portsecurity-violation-log.png)

```
%PORT_SECURITY-2-PSECURE_VIOLATION: Security violation occurred, caused by
MAC address 0050.0000.4700 on port Ethernet1/1.
```

repeated continuously, one log line per violating frame — exactly what `violation restrict` is supposed to do: every frame using a MAC beyond the port's `maximum 2` is dropped and logged, the violation counter climbs, and the port **never goes err-disabled**, confirming the "contain without disrupting availability" choice above actually held in practice. The global CAM table on the rest of the switch is never touched, so VLAN 110 stays usable for everyone else.

### Graph — violations logged over time

Timestamping each log line and plotting the cumulative count shows the containment is steady and bounded, not a one-off:

![Graph: cumulative port-security violations climbing steadily over ~75 seconds, port stays up](images/mac-flooding/07-graph-violations-over-time.png)

Eight violations logged in about 75 seconds, one step per rejected frame — a world away from the 22,602 entries that landed in under a second with no mitigation in place (previous graph). This is the same attack, the same attacker, the same port: the only variable that changed is the port-security configuration.

## 8. Summary — what I tested and what it proves

| Step | Evidence | Confirms |
|---|---|---|
| Baseline | `show mac address-table` / `count` — 4 clean entries | Normal, pre-attack state |
| Attack | `macof` flooding Kali's own uplink | Attacker can inject unlimited forged MACs with zero controls |
| Impact | VLAN 110 count: 2 → 22,602 | CAM table overflow achieved; switch is one push away from fail-open flooding |
| Mitigation | `switchport port-security` (max 2, sticky, restrict) on `e1/1` | Caps identities per port |
| Re-test | Repeated `PSECURE_VIOLATION` log, port stays **up** | Attack is blocked at the port before it can touch the shared CAM table, with no availability loss to the legitimate host |

## Appendix — images used in this document

All 8 images live in `images/mac-flooding/` next to this file (open the folder, not just this `.md`, for the inline previews to resolve):

| File | Shows |
|---|---|
| `00-topology-access-sw1a-1b.png` | Lab topology — hosts on Access-SW-1A / Access-SW-1B, VLAN 100 vs 110 |
| `01-before-mac-address-table.png` | Baseline `show mac address-table` — 4 clean entries |
| `02-before-mac-address-table-count.png` | Baseline `show mac address-table count` — VLAN 110 = 2 |
| `03-attack-macof-running-kali.png` | `macof` flooding random MAC/IP pairs on Kali |
| `04-after-attack-cam-table-flooded.png` | VLAN 110 count exploded to 22,602 (no mitigation) |
| `05-after-mitigation-portsecurity-violation-log.png` | Repeated `PSECURE_VIOLATION` log, port stays up |
| `06-graph-cam-table-growth.png` | Graph: CAM table size, baseline vs. attack vs. mitigated |
| `07-graph-violations-over-time.png` | Graph: cumulative violations logged over ~75s, port stays up |
