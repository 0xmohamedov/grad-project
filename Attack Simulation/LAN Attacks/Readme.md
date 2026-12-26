# L2 Attack Simulations — Bank Network Grad Project (HISN)

This folder documents Layer 2 attack simulations run against the bank network topology built for this graduation project in EVE-NG. Each attack was carried out end-to-end on the real lab: broken on purpose (or left at a default, vulnerable config), attacked with real Kali tooling, proven to work with evidence taken directly from the switches (not just the attacker's own tool output), then fixed with a Cisco mitigation and re-attacked to confirm the fix holds.

**Topology used:** Cisco IOL switches/routers in EVE-NG — `Distribution-1-L3` (`hq-dist1`), `Access-SW-1A` / `Access-SW-1B` (`hq-acc1`, `hq-acc1b`), bank SOC hosts (`SOC-L1-Analyst`, `SOC-L2-IR`, `Threat-Hunter`), IT hosts (`IT-PC-1`–`4`, VLAN 100), and an insider attacker host (`insider-1`, Kali) plugged into an access port — the same setup documented in the main grad-project topology file.

## Attacks documented here

| # | Attack | What it breaks | Mitigation | Doc |
|---|---|---|---|---|
| 1 | **MAC Flooding** | Overflows a switch's CAM table with forged MACs (`macof`) until it fails open and starts broadcasting all traffic, defeating VLAN-level privacy | `switchport port-security` (max MACs, sticky, violation restrict) | [`mac-flooding-attack.md`](mac-flooding-attack.md) |
| 2 | **VLAN Hopping (DTP)** | Abuses Dynamic Trunking Protocol to turn a single access port into a full 802.1Q trunk, exposing every VLAN in the domain | `switchport mode access` + `switchport nonegotiate` | [`vlan-hopping-attack.md`](vlan-hopping-attack.md) |
| 3 | **STP Root Bridge Takeover** | Forges BPDUs to make an attacker's device the STP root, hijacking the Layer 2 topology and forcing a reconvergence | `spanning-tree bpduguard enable` (access layer) + `guard root` / raised priority (distribution layer) | [`stp-root-takeover-attack.md`](stp-root-takeover-attack.md) |

Each `.md` file is self-contained and follows the same structure, so a reader can open any one of them on its own:

1. **What the attack is** — the protocol weakness being abused, in plain terms.
2. **Before the attack** — baseline config/state, proven with a real `show` command on the switch, not just assumed.
3. **Running the attack** — the exact Kali tool and steps used (`macof`, `yersinia`).
4. **Attack result** — proof the attack worked, taken from the victim device itself. Growth/traffic data is shown as a table **and** a graph rather than a string of near-identical screenshots.
5. **Validation (ping tests, logs)** — what was actually tested, including places where a test result needed a careful, honest read (e.g. a ping showing 0% loss does not always mean an attack failed — see the STP doc, Section 5).
6. **Mitigation** — the real Cisco config applied.
7. **Re-test after mitigation** — the attack repeated to confirm it's actually blocked, not just configured.
8. **Summary table** — one-line recap of what was tested and what it proves.
9. **Appendix** — every image used in the doc, with a one-line caption, and a note on anything deliberately excluded and why.

## Images

Each doc references its own subfolder under `images/` (`images/mac-flooding/`, `images/vlan-hopping/`, `images/stp-root-takeover/`). Only screenshots that add something a reader couldn't already get from the text, table, or chart are included — near-duplicate or superseded screenshots from the raw capture set were deliberately left out, and each doc's Appendix says so.

## Status

GitHub push pending — these files are provided here to be committed and pushed to the grad-project repository.
