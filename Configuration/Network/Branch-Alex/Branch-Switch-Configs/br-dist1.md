# br-dist1

Paste each block into the switch CLI in order. Lines starting with `!` are comments; IOS ignores them.

## Device basics

```
! Enter privileged EXEC mode
enable
! Enter global configuration mode
configure terminal
! Name this switch br-dist1
hostname br-dist1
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
! Create VLAN 150 (Retail Banking / Tellers)
vlan 150
 ! Name the VLAN TELLERS
 name TELLERS
! Create VLAN 190 (Customer Service)
vlan 190
 ! Name the VLAN CUSTOMER-SERVICE
 name CUSTOMER-SERVICE
! Leave configuration mode, back to privileged EXEC
end
```

## Trunks

```
! Enter global configuration mode
configure terminal
! Configure port Ethernet0/1
interface Ethernet0/1
 ! Label the port: Po1 member to br-dist2 e0/1
 description Po1 member to br-dist2 e0/1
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
 ! Label the port: LACP Po1 to br-dist2
 description LACP Po1 to br-dist2
 ! Use 802.1Q tagging on the trunk
 switchport trunk encapsulation dot1q
 ! Trunk port: carries several VLANs
 switchport mode trunk
 ! Allow only VLANs 60,120,130,150,190 on this trunk
 switchport trunk allowed vlan 60,120,130,150,190
! Configure port Ethernet0/2
interface Ethernet0/2
 ! Label the port: to br-acc1 e0/0
 description to br-acc1 e0/0
 ! Use 802.1Q tagging on the trunk
 switchport trunk encapsulation dot1q
 ! Trunk port: carries several VLANs
 switchport mode trunk
 ! Allow only VLANs 60,120,130 on this trunk
 switchport trunk allowed vlan 60,120,130
 ! Turn the interface on
 no shutdown
! Configure port Ethernet0/3
interface Ethernet0/3
 ! Label the port: to br-acc2 e0/0
 description to br-acc2 e0/0
 ! Use 802.1Q tagging on the trunk
 switchport trunk encapsulation dot1q
 ! Trunk port: carries several VLANs
 switchport mode trunk
 ! Allow only VLANs 150,190 on this trunk
 switchport trunk allowed vlan 150,190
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
! Make this switch the spanning-tree root for VLANs 60,120,130,150,190
spanning-tree vlan 60,120,130,150,190 root primary
! Leave configuration mode, back to privileged EXEC
end
```

## Dhcp

```
! Enter global configuration mode
configure terminal
! Configure the VLAN 60 interface (SVI)
interface Vlan60
 ! DHCP relay: forward PC DHCP requests to the DHCP server 192.168.4.83
 ip helper-address 192.168.4.83
! Configure the VLAN 120 interface (SVI)
interface Vlan120
 ! DHCP relay: forward PC DHCP requests to the DHCP server 192.168.4.83
 ip helper-address 192.168.4.83
! Configure the VLAN 130 interface (SVI)
interface Vlan130
 ! DHCP relay: forward PC DHCP requests to the DHCP server 192.168.4.83
 ip helper-address 192.168.4.83
! Configure the VLAN 150 interface (SVI)
interface Vlan150
 ! DHCP relay: forward PC DHCP requests to the DHCP server 192.168.4.83
 ip helper-address 192.168.4.83
! Configure the VLAN 190 interface (SVI)
interface Vlan190
 ! DHCP relay: forward PC DHCP requests to the DHCP server 192.168.4.83
 ip helper-address 192.168.4.83
! Leave configuration mode, back to privileged EXEC
end
```

## Fixes applied during testing (core link shut, Po1 member fixed)

```
! Enter global configuration mode
configure terminal
! Configure port Ethernet0/0
interface Ethernet0/0
 ! Label the port: to br-core (routed link, routing task)
 description to br-core (routed link, routing task)
 ! Turn the port off (left off until the routing task configures it)
 shutdown
! Configure port Ethernet0/1
interface Ethernet0/1
 ! Turn the port off briefly so the fix below applies cleanly (turned back on below)
 shutdown
 ! Force full duplex: LACP only bundles full-duplex ports (IOL default is half)
 duplex full
 ! Allow only VLANs 60,120,130,150,190 on this trunk
 switchport trunk allowed vlan 60,120,130,150,190
 ! Turn the interface on
 no shutdown
! Configure the logical EtherChannel Po1 (the bundle to the other distribution switch)
interface Port-channel1
 ! Allow only VLANs 60,120,130,150,190 on this trunk
 switchport trunk allowed vlan 60,120,130,150,190
! Leave configuration mode, back to privileged EXEC
end
! Save the running configuration so it survives a reboot
write memory
```
