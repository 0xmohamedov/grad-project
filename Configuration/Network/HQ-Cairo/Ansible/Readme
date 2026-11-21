# Bank network automation (Ansible) - network layer only

Configures the **network** of the bank topology from the Ansible controller (`192.168.3.178`):
VLANs, STP, trunks, LACP, access ports, SVIs, HSRP, DHCP relay, OSPF, firewall interfaces,
IPsec tunnels, static/OSPF routing.

**Not included (solution phase):** firewall policies, IPS/UTM, SSL VPN, F5, Splunk/SIEM, EDR,
ClearPass/802.1X, WLC settings. Their ports/addresses are prepared here; their configuration is not.

| Device | Platform | How Ansible talks to it | Role |
|---|---|---|---|
| hq-core1/2, hq-dist1/2, br-core | Cisco IOS / IOS-XE (L3) | SSH (`network_cli`) on Loopback0 | `ios_base`, `ios_layer2`, `ios_layer3` |
| hq-acc1-4, hq-sw-srv/mgmt/dmz, br-acc1/2, br-sw-srv/dmz | Cisco IOS / IOS-XE (L2) | SSH on the management SVI | `ios_base`, `ios_layer2` |
| hq-fgt1, hq-fgt2, br-fgt | FortiOS | REST API (`httpapi`) on `lo-mgmt` | `forti_network` |
| hq-pa1 | PAN-OS | XML API on `loopback.2` | `panos_network` |

## 1. Folder layout

```
ansible.cfg  requirements.yml  requirements.txt
inventory/hosts.yml                 devices, groups, bring-up waves
inventory/group_vars/               hq.yml branch.yml (VLAN catalogue, HSRP gateways), ios.yml fortigate.yml ...
inventory/group_vars/all/vault.yml  passwords / tokens / IPsec keys (encrypt it!)
inventory/host_vars/<device>.yml    per-device interfaces and addresses  <-- the only files you edit for the topology
roles/                              day0, ios_base, ios_layer2, ios_layer3, forti_network, panos_network
playbooks/                          00_generate_day0, 00_check_connectivity, 01_backup, 02..06 stage playbooks,
                                    site.yml (first bring-up), 07_verify, render_offline
```

## 2. Prepare the controller (once)

```bash
sudo apt install -y python3-venv git
cd ~ && cp -r /path/to/bank-network-ansible . && cd bank-network-ansible
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
ansible-galaxy collection install -r requirements.yml
```

The controller must sit on VLAN 10 (`192.168.3.178/27`, gateway `192.168.3.161`) behind `hq-sw-mgmt`.

## 3. Adjust the data

1. **Interface names** in `inventory/host_vars/*.yml` are assumptions (`GigabitEthernet1/0/x`, FortiGate `port1-3`,
   PAN `ethernet1/1-2`). Change them to your hardware or lab image (EVE-NG/GNS3 images often use `GigabitEthernet0/1`...).
   Old Catalyst / lab images that need `switchport trunk encapsulation dot1q`: set `ios_trunk_encapsulation: true` in `inventory/group_vars/ios.yml`.
2. **Secrets:** edit `inventory/group_vars/all/vault.yml` (admin user/password, enable secret, FortiGate API token,
   PAN API key, two IPsec pre-shared keys) and set `cloud_vpn_peer_ip` in `group_vars/all/main.yml`. Then:
   ```bash
   ansible-vault encrypt inventory/group_vars/all/vault.yml
   echo 'your-vault-password' > .vault_pass && chmod 600 .vault_pass     # then uncomment vault_password_file in ansible.cfg
   ```
   (or add `--ask-vault-pass` to every command below).

## 4. Read what will be sent (no device is touched)

```bash
ansible-playbook playbooks/render_offline.yml
ls rendered/hq-dist1/        # 10-base.cfg  20-layer2.cfg  30-layer3.cfg  - review them
```

## 5. Day-0 bootstrap (one time, by console)

Ansible can only configure what it can already reach, so each device gets a tiny console bootstrap
(user, SSH, a management path). Generate them:

```bash
ansible-playbook playbooks/00_generate_day0.yml
ls day0/                     # one .txt per device, contains passwords - keep private
```

Paste each file on the device console **in this order**; after each group, run the check shown.

| Order | Devices | Why first |
|---|---|---|
| 1 | `hq-sw-mgmt`, `hq-core1` | the controller hangs off them |
| 2 | `hq-core2` | reached through the core1-core2 link |
| 3 | `hq-fgt1`, `hq-fgt2`, `hq-pa1` | reached through the cores. FortiGate: after pasting run `execute api-user generate-key ansible` and put the token in the vault. PAN: create the API user/key (comment at the end of its file) |
| 4 | `hq-dist1`, `hq-dist2` | reached through the cores |
| 5 | `hq-acc1-4`, `hq-sw-srv`, `hq-sw-dmz` | reached through the distribution / firewalls |
| 6 | `br-fgt` first, then `br-core`, `br-acc1/2`, `br-sw-srv`, `br-sw-dmz` | the branch is reached through the HQ <-> Alexandria IPsec tunnel, so `br-fgt` must already have its tunnel (its day-0 file contains it) |

Check reachability of what is already up:

```bash
ansible-playbook playbooks/00_check_connectivity.yml --limit wave1
```

## 6. First bring-up, wave by wave

`site.yml` configures outward from the controller. Run one wave, verify, then the next:

```bash
ansible-playbook playbooks/01_backup.yml --limit wave1                  # save the current configs
ansible-playbook playbooks/site.yml --tags wave1 --check --diff         # dry run, shows the exact config diff
ansible-playbook playbooks/site.yml --tags wave1                        # apply
ansible-playbook playbooks/07_verify.yml --limit wave1                  # OSPF neighbours, HSRP, LACP, STP
# repeat for wave2 ... wave6   (or drop --tags to run all waves in order)
```

Wave 4 runs `serial: 1` (dist1, then dist2) so the HSRP pair is never taken down together.
Any failure stops the run (`any_errors_fatal`).

Why waves? A device can only be configured once the controller can reach it, and reachability is built by the
earlier waves (core -> firewalls -> distribution -> access -> branch over the tunnel).

## 7. Day-2 changes

After the first bring-up, change the YAML and run the matching stage, on one device first:

```bash
ansible-playbook playbooks/03_ios_layer2.yml --limit hq-acc3 --check --diff    # e.g. new VLAN or port range
ansible-playbook playbooks/03_ios_layer2.yml --limit hq-acc3
ansible-playbook playbooks/04_ios_layer3.yml --limit hq-dist1                   # SVIs / HSRP / OSPF
ansible-playbook playbooks/05_fortigate_network.yml --limit hq-fgt2
```

Roll back with the file saved by `01_backup.yml` in `backups/` (`configure replace flash:...` on IOS-XE, restore on FortiGate/PAN).

## 8. What was verified, and what was not

Verified here: all playbooks pass `--syntax-check`; the IOS configs and day-0 files render for all 16 switches and 3 FortiGates and were read through against the design; every FortiGate task parameter was validated against the installed `fortinet.fortios` module specs; the OSPF/HSRP/LACP assertions in `07_verify.yml` were tested against sample output.

**Not verified:** nothing has been applied to a real device or lab image, so expect small platform differences (interface names, a command your IOS version words differently). The Palo Alto role and day-0 use `paloaltonetworks.panos` / PAN-OS CLI written from the module documentation; that collection could not be downloaded in the build sandbox, so test `hq-pa1` first in the lab. IOS `no shutdown` lines on SVIs/loopbacks are re-sent every run, so those tasks report "changed" even when nothing changed.

## 9. Design findings (differences from the diagram / Word report)

Found while turning the design into configuration. Decide whether to update the diagram or the YAML.

1. **Management addressing.** VLAN 5 only exists as a layer-2 VLAN on distribution + access switches. So: cores, distribution, branch core and all firewalls are managed on a **loopback** (`Lo0`, `lo-mgmt`, `loopback.2`); the cores keep their documented `192.168.4.2/.3` on `Loopback1`.
2. **Zone switches** only connect to a firewall or core, never to VLAN 5, so their management IPs are in their own zone: `hq-sw-srv 192.168.3.198`, `hq-sw-mgmt 192.168.3.162`, `hq-sw-dmz 192.168.3.231`, `br-sw-dmz 192.168.16.218` (diagram shows `192.168.4.11-.13` and `192.168.16.199`). `br-core` uses `192.168.16.193` (the VLAN 5 gateway) instead of `.194`.
3. **FortiGate-2 <-> Core 1** has an IP plan (`192.168.6.4/30`) but no line on the diagram; the playbooks assume the link exists.
4. **IPsec to Alexandria** is drawn from FortiGate-2, so `hq-fgt2` terminates both tunnels (Alexandria and cloud); `hq-fgt1` only has the ISP-1 edge.
5. **FGCP HA** is drawn between the FortiGates, but their LAN/WAN addresses differ, so they are configured as two independent units (DMZ gateway `192.168.3.225` is VRRP, FGT1 master). If you build an FGCP cluster, set it up by hand and run the playbook against the primary only.
6. The link labels `ISP-1 198.51.100.0/30` / `ISP-2 192.0.2.0/30` in the diagram do not match the WAN addresses (`198.51.100.4/30`, `192.0.2.4/30`); the playbooks use the WAN addresses (`.6`, gateway `.5`).
7. The Wireless Controllers are not automated (vendor specific); their switch ports are already trunks (VLANs 5, 90, 100).

## 10. Hardening still to add (later phases)

OSPF authentication, DHCP snooping + dynamic ARP inspection, port-security, 802.1X/MAB with ClearPass, TACACS+/RADIUS for device login,
SNMPv3, syslog to Splunk, shutting unused ports into VLAN 999, firewall policies and logging.
