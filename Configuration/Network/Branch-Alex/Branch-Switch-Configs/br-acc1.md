# br-acc1

Paste each block into the switch CLI in order. Lines starting with `!` are comments; IOS ignores them.

## Device basics

```
! Enter privileged EXEC mode
enable
! Enter global configuration mode
configure terminal
! Name this switch br-acc1
hostname br-acc1
! Local admin user admin, full rights (privilege 15), password 123
username admin privilege 15 secret 123
! Password for privileged (enable) mode: 123
enable secret 123
! Stop the switch from treating typos as hostnames to resolve
no ip domain lookup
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
 ! IP address 192.168.4.68 mask 255.255.255.240
 ip address 192.168.4.68 255.255.255.240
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
! Create VLAN 60 (ATM / ITM (PCI))
vlan 60
 ! Name the VLAN ATM-ITM-PCI
 name ATM-ITM-PCI
! Create VLAN 120 (HR & Administration / Branch Mgmt-HR)
vlan 120
 ! Name the VLAN BRANCH-HR
 name BRANCH-HR
! Create VLAN 130 (Finance & Treasury / Back Office)
vlan 130
 ! Name the VLAN BACK-OFFICE
 name BACK-OFFICE
! Configure port Ethernet0/2
interface Ethernet0/2
 ! Label the port: Mgr-PC-1-192.168.4.116
 description Mgr-PC-1-192.168.4.116
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 120 (HR & Administration / Branch Mgmt-HR)
 switchport access vlan 120
 ! Turn the interface on
 no shutdown
! Configure port Ethernet0/3
interface Ethernet0/3
 ! Label the port: Mgr-PC-2-192.168.4.117
 description Mgr-PC-2-192.168.4.117
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 120 (HR & Administration / Branch Mgmt-HR)
 switchport access vlan 120
 ! Turn the interface on
 no shutdown
! Configure port Ethernet1/0
interface Ethernet1/0
 ! Label the port: Ops-PC-1-192.168.4.132
 description Ops-PC-1-192.168.4.132
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 130 (Finance & Treasury / Back Office)
 switchport access vlan 130
 ! Turn the interface on
 no shutdown
! Configure port Ethernet1/1
interface Ethernet1/1
 ! Label the port: Ops-PC-2-192.168.4.133
 description Ops-PC-2-192.168.4.133
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 130 (Finance & Treasury / Back Office)
 switchport access vlan 130
 ! Turn the interface on
 no shutdown
! Configure port Ethernet1/2
interface Ethernet1/2
 ! Label the port: Ops-PC-3-192.168.4.134
 description Ops-PC-3-192.168.4.134
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 130 (Finance & Treasury / Back Office)
 switchport access vlan 130
 ! Turn the interface on
 no shutdown
! Configure port Ethernet1/3
interface Ethernet1/3
 ! Label the port: ATM-1-192.168.4.100
 description ATM-1-192.168.4.100
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 60 (ATM / ITM (PCI))
 switchport access vlan 60
 ! Turn the interface on
 no shutdown
! Configure port Ethernet2/0
interface Ethernet2/0
 ! Label the port: ATM-2-192.168.4.101
 description ATM-2-192.168.4.101
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 60 (ATM / ITM (PCI))
 switchport access vlan 60
 ! Turn the interface on
 no shutdown
! Configure port Ethernet2/1
interface Ethernet2/1
 ! Label the port: ITM-192.168.4.102
 description ITM-192.168.4.102
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 60 (ATM / ITM (PCI))
 switchport access vlan 60
 ! Turn the interface on
 no shutdown
! Leave configuration mode, back to privileged EXEC
end
```

## Trunks

```
! Enter global configuration mode
configure terminal
! Configure port Ethernet0/0
interface Ethernet0/0
 ! Label the port: to br-dist1
 description to br-dist1
 ! Use 802.1Q tagging on the trunk
 switchport trunk encapsulation dot1q
 ! Trunk port: carries several VLANs
 switchport mode trunk
 ! Allow only VLANs 60,120,130 on this trunk
 switchport trunk allowed vlan 60,120,130
 ! Turn the interface on
 no shutdown
! Configure port Ethernet0/1
interface Ethernet0/1
 ! Label the port: to br-dist2
 description to br-dist2
 ! Use 802.1Q tagging on the trunk
 switchport trunk encapsulation dot1q
 ! Trunk port: carries several VLANs
 switchport mode trunk
 ! Allow only VLANs 60,120,130 on this trunk
 switchport trunk allowed vlan 60,120,130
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
! Configure port Ethernet1/3
interface Ethernet1/3
 ! PortFast: the port comes up immediately (end device or router, not a switch)
 spanning-tree portfast
! Configure port Ethernet2/0
interface Ethernet2/0
 ! PortFast: the port comes up immediately (end device or router, not a switch)
 spanning-tree portfast
! Configure port Ethernet2/1
interface Ethernet2/1
 ! PortFast: the port comes up immediately (end device or router, not a switch)
 spanning-tree portfast
! Leave configuration mode, back to privileged EXEC
end
```
