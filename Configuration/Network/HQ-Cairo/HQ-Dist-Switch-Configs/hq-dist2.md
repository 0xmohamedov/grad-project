# hq-dist2

Paste each block into the switch CLI in order. Lines starting with `!` are comments; IOS ignores them.

## Device basics

```
! Enter privileged EXEC mode
enable
! Enter global configuration mode
configure terminal
! Name this switch hq-dist2
hostname hq-dist2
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
! Create VLAN 120 (HR & Administration / Branch Mgmt-HR)
vlan 120
 ! Name the VLAN HR-ADMIN
 name HR-ADMIN
! Create VLAN 130 (Finance & Treasury / Back Office)
vlan 130
 ! Name the VLAN FIN-TREASURY
 name FIN-TREASURY
! Create VLAN 140 (Printers / IoT)
vlan 140
 ! Name the VLAN PRINTERS-IOT
 name PRINTERS-IOT
! Leave configuration mode, back to privileged EXEC
end
```

## Trunks

```
! Enter global configuration mode
configure terminal
! Configure port Ethernet0/2
interface Ethernet0/2
 ! Label the port: Po1 member to hq-dist1 e0/2
 description Po1 member to hq-dist1 e0/2
 ! Use 802.1Q tagging on the trunk
 switchport trunk encapsulation dot1q
 ! Trunk port: carries several VLANs
 switchport mode trunk
 ! Join EtherChannel Po1 using LACP (active = start the negotiation)
 channel-group 1 mode active
 ! Turn the interface on
 no shutdown
! Configure the logical EtherChannel Po1 (the bundle to the other distribution switch)
interface Port-channel1
 ! Label the port: LACP Po1 to hq-dist1
 description LACP Po1 to hq-dist1
 ! Use 802.1Q tagging on the trunk
 switchport trunk encapsulation dot1q
 ! Trunk port: carries several VLANs
 switchport mode trunk
 ! Allow only VLANs 100,110,120,130,140 on this trunk
 switchport trunk allowed vlan 100,110,120,130,140
! Configure port Ethernet0/3
interface Ethernet0/3
 ! Label the port: to hq-acc1a e0/1
 description to hq-acc1a e0/1
 ! Use 802.1Q tagging on the trunk
 switchport trunk encapsulation dot1q
 ! Trunk port: carries several VLANs
 switchport mode trunk
 ! Allow only VLANs 100,110 on this trunk
 switchport trunk allowed vlan 100,110
 ! Turn the interface on
 no shutdown
! Configure port Ethernet1/0
interface Ethernet1/0
 ! Label the port: to hq-acc1b e0/1
 description to hq-acc1b e0/1
 ! Use 802.1Q tagging on the trunk
 switchport trunk encapsulation dot1q
 ! Trunk port: carries several VLANs
 switchport mode trunk
 ! Allow only VLANs 100,110 on this trunk
 switchport trunk allowed vlan 100,110
 ! Turn the interface on
 no shutdown
! Configure port Ethernet1/1
interface Ethernet1/1
 ! Label the port: to hq-acc2a e0/1
 description to hq-acc2a e0/1
 ! Use 802.1Q tagging on the trunk
 switchport trunk encapsulation dot1q
 ! Trunk port: carries several VLANs
 switchport mode trunk
 ! Allow only VLANs 120,130 on this trunk
 switchport trunk allowed vlan 120,130
 ! Turn the interface on
 no shutdown
! Configure port Ethernet1/2
interface Ethernet1/2
 ! Label the port: to hq-acc2b e0/1
 description to hq-acc2b e0/1
 ! Use 802.1Q tagging on the trunk
 switchport trunk encapsulation dot1q
 ! Trunk port: carries several VLANs
 switchport mode trunk
 ! Allow only VLANs 120,130 on this trunk
 switchport trunk allowed vlan 120,130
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
! Backup spanning-tree root for VLANs 100,110,120,130,140
spanning-tree vlan 100,110,120,130,140 root secondary
! Leave configuration mode, back to privileged EXEC
end
```

## Dhcp

```
! Enter global configuration mode
configure terminal
! Configure the VLAN 100 interface (SVI)
interface Vlan100
 ! DHCP relay: forward PC DHCP requests to the DHCP server 192.168.2.132
 ip helper-address 192.168.2.132
! Configure the VLAN 110 interface (SVI)
interface Vlan110
 ! DHCP relay: forward PC DHCP requests to the DHCP server 192.168.2.132
 ip helper-address 192.168.2.132
! Configure the VLAN 120 interface (SVI)
interface Vlan120
 ! DHCP relay: forward PC DHCP requests to the DHCP server 192.168.2.132
 ip helper-address 192.168.2.132
! Configure the VLAN 130 interface (SVI)
interface Vlan130
 ! DHCP relay: forward PC DHCP requests to the DHCP server 192.168.2.132
 ip helper-address 192.168.2.132
! Leave configuration mode, back to privileged EXEC
end
```

## Fixes applied during testing (core links shut, Po1 member fixed)

```
! Enter global configuration mode
configure terminal
! Configure several ports at once: Ethernet0/0 - 1
interface range Ethernet0/0 - 1
 ! Label the port: to core (routed link, routing task)
 description to core (routed link, routing task)
 ! Turn the port off (left off until the routing task configures it)
 shutdown
! Configure port Ethernet0/2
interface Ethernet0/2
 ! Turn the port off briefly so the fix below applies cleanly (turned back on below)
 shutdown
 ! Force full duplex: LACP only bundles full-duplex ports (IOL default is half)
 duplex full
 ! Allow only VLANs 100,110,120,130,140 on this trunk
 switchport trunk allowed vlan 100,110,120,130,140
 ! Turn the interface on
 no shutdown
! Configure the logical EtherChannel Po1 (the bundle to the other distribution switch)
interface Port-channel1
 ! Allow only VLANs 100,110,120,130,140 on this trunk
 switchport trunk allowed vlan 100,110,120,130,140
! Leave configuration mode, back to privileged EXEC
end
! Save the running configuration so it survives a reboot
write memory
```
