# hq-sw-mgmt

Paste each block into the switch CLI in order. Lines starting with `!` are comments; IOS ignores them.

## Device basics

```
! Enter privileged EXEC mode
enable
! Enter global configuration mode
configure terminal
! Name this switch hq-sw-mgmt
hostname hq-sw-mgmt
! Local admin user admin, full rights (privilege 15), password 123
username admin privilege 15 secret 123
! Password for privileged (enable) mode: 123
enable secret 123
! Domain name hisn.com (needed to create the SSH key)
ip domain name hisn.com
! Create a 2048-bit RSA key so SSH can work
crypto key generate rsa modulus 2048
! Add date and time (with milliseconds) to every log message
service timestamps log datetime msec localtime
! Create VLAN 10 (management)
vlan 10
 ! Name the VLAN OOB-MGMT
 name OOB-MGMT
! Configure port Ethernet1/3
interface Ethernet1/3
 ! Label the port: OOB-MGMT to sw-oob
 description OOB-MGMT to sw-oob
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 10 (management)
 switchport access vlan 10
 ! PortFast: the port comes up immediately (end device or router, not a switch)
 spanning-tree portfast
 ! Turn the interface on
 no shutdown
! Configure the VLAN 10 interface (SVI)
interface Vlan10
 ! Label the port: OOB-MGMT
 description OOB-MGMT
 ! IP address 192.168.2.82 mask 255.255.255.224
 ip address 192.168.2.82 255.255.255.224
 ! Turn the interface on
 no shutdown
! Pure Layer-2 switch: routing off (needed for ip default-gateway)
no ip routing
! Gateway for the switch's own management traffic: 192.168.2.65
ip default-gateway 192.168.2.65
! Sync the clock from 192.168.2.130 (AD-DC)
ntp server 192.168.2.130
! Send syslog messages to 192.168.2.102 (Splunk Indexer)
logging host 192.168.2.102
! Console line settings
line con 0
 ! Stop log messages from breaking the line you are typing
 logging synchronous
! Remote access (SSH) lines settings
line vty 0 4
 ! Allow SSH only on remote lines (no Telnet)
 transport input ssh
 ! Log in with the local username and password
 login local
! Leave configuration mode, back to privileged EXEC
end
```

## VLANs + access ports

```
! Enter global configuration mode
configure terminal
! Turn VTP off: VLANs are created locally on each switch
vtp mode transparent
! Create VLAN 20 (security / management servers)
vlan 20
 ! Name the VLAN SEC-MGMT-SERVERS
 name SEC-MGMT-SERVERS
! Configure port Ethernet0/0
interface Ethernet0/0
 ! Label the port: to hq-core1 e1/3 (gateway 192.168.2.97)
 description to hq-core1 e1/3 (gateway 192.168.2.97)
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 20 (security / management servers)
 switchport access vlan 20
 ! Turn the interface on
 no shutdown
! Configure port Ethernet0/1
interface Ethernet0/1
 ! Label the port: Splunk-Search-Head-192.168.2.99
 description Splunk-Search-Head-192.168.2.99
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 20 (security / management servers)
 switchport access vlan 20
 ! Turn the interface on
 no shutdown
! Configure port Ethernet0/2
interface Ethernet0/2
 ! Label the port: Splunk-SOAR-192.168.2.100
 description Splunk-SOAR-192.168.2.100
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 20 (security / management servers)
 switchport access vlan 20
 ! Turn the interface on
 no shutdown
! Configure port Ethernet0/3
interface Ethernet0/3
 ! Label the port: EDR-Management-192.168.2.101
 description EDR-Management-192.168.2.101
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 20 (security / management servers)
 switchport access vlan 20
 ! Turn the interface on
 no shutdown
! Configure port Ethernet1/0
interface Ethernet1/0
 ! Label the port: Splunk-Indexer-192.168.2.102
 description Splunk-Indexer-192.168.2.102
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 20 (security / management servers)
 switchport access vlan 20
 ! Turn the interface on
 no shutdown
! Configure port Ethernet1/1
interface Ethernet1/1
 ! Label the port: Splunk-Deploy-Server-192.168.2.103
 description Splunk-Deploy-Server-192.168.2.103
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 20 (security / management servers)
 switchport access vlan 20
 ! Turn the interface on
 no shutdown
! Configure port Ethernet1/2
interface Ethernet1/2
 ! Label the port: Admin-Jump-Host-192.168.2.104
 description Admin-Jump-Host-192.168.2.104
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 20 (security / management servers)
 switchport access vlan 20
 ! Turn the interface on
 no shutdown
! Configure port Ethernet2/0
interface Ethernet2/0
 ! Label the port: ClearPass-NAC-192.168.2.98
 description ClearPass-NAC-192.168.2.98
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 20 (security / management servers)
 switchport access vlan 20
 ! Turn the interface on
 no shutdown
! Leave configuration mode, back to privileged EXEC
end
```

## Spanning-tree

```
! Enter global configuration mode
configure terminal
! Use Rapid PVST+ (fast spanning tree, one instance per VLAN)
spanning-tree mode rapid-pvst
! Include the VLAN ID in the bridge ID
spanning-tree extend system-id
! Configure port Ethernet0/0
interface Ethernet0/0
 ! PortFast: the port comes up immediately (end device or router, not a switch)
 spanning-tree portfast
! Configure port Ethernet0/1
interface Ethernet0/1
 ! PortFast: the port comes up immediately (end device or router, not a switch)
 spanning-tree portfast
! Configure port Ethernet0/2
interface Ethernet0/2
 ! PortFast: the port comes up immediately (end device or router, not a switch)
 spanning-tree portfast
! Configure port Ethernet0/3
interface Ethernet0/3
 ! PortFast: the port comes up immediately (end device or router, not a switch)
 spanning-tree portfast
! Configure port Ethernet1/0
interface Ethernet1/0
 ! PortFast: the port comes up immediately (end device or router, not a switch)
 spanning-tree portfast
! Configure port Ethernet1/1
interface Ethernet1/1
 ! PortFast: the port comes up immediately (end device or router, not a switch)
 spanning-tree portfast
! Configure port Ethernet1/2
interface Ethernet1/2
 ! PortFast: the port comes up immediately (end device or router, not a switch)
 spanning-tree portfast
! Configure port Ethernet2/0
interface Ethernet2/0
 ! PortFast: the port comes up immediately (end device or router, not a switch)
 spanning-tree portfast
! Leave configuration mode, back to privileged EXEC
end
```
