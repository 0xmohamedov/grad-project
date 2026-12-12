# br-sw-srv

Paste each block into the switch CLI in order. Lines starting with `!` are comments; IOS ignores them.

## Device basics

```
! Enter privileged EXEC mode
enable
! Enter global configuration mode
configure terminal
! Name this switch br-sw-srv
hostname br-sw-srv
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
! Configure port Ethernet3/3
interface Ethernet3/3
 ! Label the port: OOB-MGMT to br-sw-oob
 description OOB-MGMT to br-sw-oob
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
 ! IP address 192.168.4.70 mask 255.255.255.240
 ip address 192.168.4.70 255.255.255.240
 ! Turn the interface on
 no shutdown
! Pure Layer-2 switch: routing off (needed for ip default-gateway)
no ip routing
! Gateway for the switch's own management traffic: 192.168.4.72
ip default-gateway 192.168.4.72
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
! Create VLAN 30 (servers)
vlan 30
 ! Name the VLAN BRANCH-SERVERS
 name BRANCH-SERVERS
! Configure port Ethernet0/0
interface Ethernet0/0
 ! Label the port: to br-core e0/1 (gateway 192.168.4.81)
 description to br-core e0/1 (gateway 192.168.4.81)
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 30 (servers)
 switchport access vlan 30
 ! Turn the interface on
 no shutdown
! Configure port Ethernet0/1
interface Ethernet0/1
 ! Label the port: AD-RODC-192.168.4.82
 description AD-RODC-192.168.4.82
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 30 (servers)
 switchport access vlan 30
 ! Turn the interface on
 no shutdown
! Configure port Ethernet0/2
interface Ethernet0/2
 ! Label the port: DHCP-DNS-192.168.4.83
 description DHCP-DNS-192.168.4.83
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 30 (servers)
 switchport access vlan 30
 ! Turn the interface on
 no shutdown
! Configure port Ethernet0/3
interface Ethernet0/3
 ! Label the port: Backup-NAS-192.168.4.84
 description Backup-NAS-192.168.4.84
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 30 (servers)
 switchport access vlan 30
 ! Turn the interface on
 no shutdown
! Configure port Ethernet1/0
interface Ethernet1/0
 ! Label the port: Splunk-Heavy-Fwd-192.168.4.85
 description Splunk-Heavy-Fwd-192.168.4.85
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 30 (servers)
 switchport access vlan 30
 ! Turn the interface on
 no shutdown
! Configure port Ethernet1/1
interface Ethernet1/1
 ! Label the port: EDR-Relay-192.168.4.86
 description EDR-Relay-192.168.4.86
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 30 (servers)
 switchport access vlan 30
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
! Leave configuration mode, back to privileged EXEC
end
```
