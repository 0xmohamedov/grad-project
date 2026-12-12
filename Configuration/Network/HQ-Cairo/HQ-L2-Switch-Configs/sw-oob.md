# sw-oob

Paste each block into the switch CLI in order. Lines starting with `!` are comments; IOS ignores them.

## Device basics

```
! Enter privileged EXEC mode
enable
! Enter global configuration mode
configure terminal
! Name this switch sw-oob
hostname sw-oob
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
! Pure Layer-2 switch: routing off (needed for ip default-gateway)
no ip routing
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
! Create VLAN 10 (management)
vlan 10
 ! Name the VLAN OOB-MGMT
 name OOB-MGMT
! Create VLAN 900 (EVE-NG management network)
vlan 900
 ! Name the VLAN EVE-MGMT
 name EVE-MGMT
! Configure port Ethernet0/0
interface Ethernet0/0
 ! Label the port: to MGMT-NET (EVE-NG management)
 description to MGMT-NET (EVE-NG management)
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 900 (EVE-NG management network)
 switchport access vlan 900
 ! Turn the interface on
 no shutdown
! Configure port Ethernet0/2
interface Ethernet0/2
 ! Label the port: to FortiGate-Branch port3 (mgmt)
 description to FortiGate-Branch port3 (mgmt)
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 900 (EVE-NG management network)
 switchport access vlan 900
 ! Turn the interface on
 no shutdown
! Configure several ports at once: Ethernet0/3 , Ethernet1/0 - 3 , Ethernet2/0 - 3 , Ethernet3/0 - 3
interface range Ethernet0/3 , Ethernet1/0 - 3 , Ethernet2/0 - 3 , Ethernet3/0 - 3
 ! Label the port: OOB port for a device e1/3
 description OOB port for a device e1/3
 ! Access port: carries one VLAN to an end device
 switchport mode access
 ! Put this port in VLAN 10 (management)
 switchport access vlan 10
 ! Turn the interface on
 no shutdown
! Leave configuration mode, back to privileged EXEC
end
```

## Trunks

```
! Enter global configuration mode
configure terminal
! Configure port Ethernet0/1
interface Ethernet0/1
 ! Label the port: to sw-edge e0/3 (10,900)
 description to sw-edge e0/3 (10,900)
 ! Use 802.1Q tagging on the trunk
 switchport trunk encapsulation dot1q
 ! Trunk port: carries several VLANs
 switchport mode trunk
 ! Allow only VLANs 10,900 on this trunk
 switchport trunk allowed vlan 10,900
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
! Configure several ports at once: Ethernet0/0 , Ethernet0/2 - 3 , Ethernet1/0 - 3 , Ethernet2/0 - 3 , Ethernet3/0 - 3
interface range Ethernet0/0 , Ethernet0/2 - 3 , Ethernet1/0 - 3 , Ethernet2/0 - 3 , Ethernet3/0 - 3
 ! PortFast: the port comes up immediately (end device or router, not a switch)
 spanning-tree portfast
! Leave configuration mode, back to privileged EXEC
end
```

## Fixes applied during testing (MGMT-NET port was left shut)

```
! Enter global configuration mode
configure terminal
! Configure port Ethernet0/0
interface Ethernet0/0
 ! Turn the interface on
 no shutdown
! Leave configuration mode, back to privileged EXEC
end
! Save the running configuration so it survives a reboot
write memory
```
