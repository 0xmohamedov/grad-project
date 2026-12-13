# sw-oob

Paste each block into the switch CLI in order.

## Device basics

```
enable
configure terminal
hostname sw-oob
username admin privilege 15 secret 123
enable secret 123
ip domain name hisn.com
crypto key generate rsa modulus 2048
service timestamps log datetime msec localtime
no ip routing
line con 0
 logging synchronous
line vty 0 4
 transport input ssh
 login local
end
```

## VLANs + access ports

```
configure terminal
vtp mode transparent
vlan 10
 name OOB-MGMT
vlan 900
 name EVE-MGMT
interface Ethernet0/0
 description to MGMT-NET (EVE-NG management)
 switchport mode access
 switchport access vlan 900
 no shutdown
interface Ethernet0/2
 description to FortiGate-Branch port3 (mgmt)
 switchport mode access
 switchport access vlan 900
 no shutdown
interface range Ethernet0/3 , Ethernet1/0 - 3 , Ethernet2/0 - 3 , Ethernet3/0 - 3
 description OOB port for a device e1/3
 switchport mode access
 switchport access vlan 10
 no shutdown
end
```

## Trunks

```
configure terminal
interface Ethernet0/1
 description to sw-edge e0/3 (10,900)
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,900
 no shutdown
end
```

## Spanning-tree

```
configure terminal
spanning-tree mode rapid-pvst
spanning-tree extend system-id
interface range Ethernet0/0 , Ethernet0/2 - 3 , Ethernet1/0 - 3 , Ethernet2/0 - 3 , Ethernet3/0 - 3
 spanning-tree portfast
end
```

## Fixes applied during testing (MGMT-NET port was left shut)

```
configure terminal
interface Ethernet0/0
 no shutdown
end
write memory
```
