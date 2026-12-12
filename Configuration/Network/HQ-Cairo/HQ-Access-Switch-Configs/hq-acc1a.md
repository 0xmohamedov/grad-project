# hq-acc1a

Paste each block into the switch CLI in order. Lines starting with `!` are comments; IOS ignores them.

## Device basics

```
! Enter privileged EXEC mode
enable
! Enter global configuration mode
configure terminal
! Name this switch hq-acc1a
hostname hq-acc1a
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
 ! IP address 192.168.2.72 mask 255.255.255.224
 ip address 192.168.2.72 255.255.255.224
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
! Create VLAN 100 (IT & Infrastructure)
vlan 100
 ! Name the VLAN IT-INFRA
 name IT-INFRA
! Create VLAN 110 (SOC / NOC)
vlan 110
 ! Name the VLAN SOC-NOC
 name SOC-NOC
! Configure port Ethernet0/2
interface Ethernet0/2
 ! Label the port: IT-PC-1-192.168.0.4
 description IT-PC-1-192.168.0.4
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 100 (IT & Infrastructure)
 switchport access vlan 100
 ! Turn the interface on
 no shutdown
! Configure port Ethernet0/3
interface Ethernet0/3
 ! Label the port: IT-PC-2-192.168.0.5
 description IT-PC-2-192.168.0.5
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 100 (IT & Infrastructure)
 switchport access vlan 100
 ! Turn the interface on
 no shutdown
! Configure port Ethernet1/0
interface Ethernet1/0
 ! Label the port: SOC-L1-Analyst-192.168.0.68
 description SOC-L1-Analyst-192.168.0.68
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 110 (SOC / NOC)
 switchport access vlan 110
 ! Turn the interface on
 no shutdown
! Configure port Ethernet1/1
interface Ethernet1/1
 ! Label the port: SOC-L2-IR-192.168.0.69
 description SOC-L2-IR-192.168.0.69
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 110 (SOC / NOC)
 switchport access vlan 110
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
 ! Label the port: to hq-dist1
 description to hq-dist1
 ! Use 802.1Q tagging on the trunk
 switchport trunk encapsulation dot1q
 ! Trunk port: carries several VLANs
 switchport mode trunk
 ! Allow only VLANs 100,110 on this trunk
 switchport trunk allowed vlan 100,110
 ! Turn the interface on
 no shutdown
! Configure port Ethernet0/1
interface Ethernet0/1
 ! Label the port: to hq-dist2
 description to hq-dist2
 ! Use 802.1Q tagging on the trunk
 switchport trunk encapsulation dot1q
 ! Trunk port: carries several VLANs
 switchport mode trunk
 ! Allow only VLANs 100,110 on this trunk
 switchport trunk allowed vlan 100,110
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
! Leave configuration mode, back to privileged EXEC
end
```
