# hq-dist2

Paste each block into the switch CLI in order.

## Device basics

```
enable
configure terminal
hostname hq-dist2
username admin privilege 15 secret 123
enable secret 123
no ip domain lookup
ip domain name hisn.com
crypto key generate rsa modulus 2048
service timestamps log datetime msec localtime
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
vlan 100
 name IT-INFRA
vlan 110
 name SOC-NOC
vlan 120
 name HR-ADMIN
vlan 130
 name FIN-TREASURY
vlan 140
 name PRINTERS-IOT
end
```

## Enable routing and VLAN interfaces

```
configure terminal
ip routing
interface Vlan100
 description IT-INFRA
 ip address 192.168.0.3 255.255.255.192
 no shutdown
interface Vlan110
 description SOC-NOC
 ip address 192.168.0.67 255.255.255.192
 no shutdown
interface Vlan120
 description HR-ADMIN
 ip address 192.168.2.195 255.255.255.224
 no shutdown
interface Vlan130
 description FIN-TREASURY
 ip address 192.168.0.131 255.255.255.192
 no shutdown
interface Vlan140
 description PRINTERS-IOT
 ip address 192.168.0.195 255.255.255.192
 no shutdown
end
```

## Trunks

```
configure terminal
interface Ethernet0/2
 description Po1 member to hq-dist1 e0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 1 mode active
 no shutdown
interface Port-channel1
 description LACP Po1 to hq-dist1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 100,110,120,130,140
interface Ethernet0/3
 description to hq-acc1a e0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 100,110
 no shutdown
interface Ethernet1/0
 description to hq-acc1b e0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 100,110
 no shutdown
interface Ethernet1/1
 description to hq-acc2a e0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 120,130
 no shutdown
interface Ethernet1/2
 description to hq-acc2b e0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 120,130
 no shutdown
end
```

## Spanning-tree

```
configure terminal
spanning-tree mode rapid-pvst
spanning-tree extend system-id
spanning-tree vlan 100,110,120,130,140 root secondary
end
```

## Dhcp

```
configure terminal
interface Vlan100
 ip helper-address 192.168.2.132
interface Vlan110
 ip helper-address 192.168.2.132
interface Vlan120
 ip helper-address 192.168.2.132
interface Vlan130
 ip helper-address 192.168.2.132
end
```

## Fixes applied during testing (core links are shut down to avoid stp problems until routing: configure "no switchport" + IP before "no shutdown")

```
configure terminal
interface range Ethernet0/0 - 1
 description to core (routed link, routing task)
 shutdown
interface Ethernet0/2
 shutdown
 duplex full
 switchport trunk allowed vlan 100,110,120,130,140
 no shutdown
interface Port-channel1
 switchport trunk allowed vlan 100,110,120,130,140
end
write memory
```
