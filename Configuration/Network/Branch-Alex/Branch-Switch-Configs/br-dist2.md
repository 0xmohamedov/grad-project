# br-dist2

Paste each block into the switch CLI in order.

## Device basics

```
enable
configure terminal
hostname br-dist2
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
vlan 60
 name ATM-ITM-PCI
vlan 120
 name BRANCH-HR
vlan 130
 name BACK-OFFICE
vlan 150
 name TELLERS
vlan 190
 name CUSTOMER-SERVICE
end
```

## Enable Inter-VLAN interfaces

```
configure terminal
ip routing
interface Vlan60
 description ATM-ITM-PCI
 ip address 192.168.4.99 255.255.255.240
 no shutdown
interface Vlan120
 description BRANCH-HR
 ip address 192.168.4.115 255.255.255.240
 no shutdown
interface Vlan130
 description BACK-OFFICE
 ip address 192.168.4.131 255.255.255.240
 no shutdown
interface Vlan150
 description TELLERS
 ip address 192.168.4.3 255.255.255.224
 no shutdown
interface Vlan190
 description CUSTOMER-SERVICE
 ip address 192.168.4.35 255.255.255.224
 no shutdown
end
```

## Trunks

```
configure terminal
interface Ethernet0/1
 description Po1 member to br-dist1 e0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 1 mode active
 no shutdown
interface Port-channel1
 description LACP Po1 to br-dist1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 60,120,130,150,190
interface Ethernet0/2
 description to br-acc1 e0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 60,120,130
 no shutdown
interface Ethernet0/3
 description to br-acc2 e0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 150,190
 no shutdown
end
```

## Spanning-tree

```
configure terminal
spanning-tree mode rapid-pvst
spanning-tree extend system-id
spanning-tree vlan 60,120,130,150,190 root secondary
end
```

## Dhcp

```
configure terminal
interface Vlan60
 ip helper-address 192.168.4.83
interface Vlan120
 ip helper-address 192.168.4.83
interface Vlan130
 ip helper-address 192.168.4.83
interface Vlan150
 ip helper-address 192.168.4.83
interface Vlan190
 ip helper-address 192.168.4.83
end
```

## Fixes applied during testing (core links are shut down to avoid stp problems until routing: configure "no switchport" + IP before "no shutdown")

```
configure terminal
interface Ethernet0/0
 description to br-core (routed link, routing task)
 shutdown
interface Ethernet0/1
 shutdown
 duplex full
 switchport trunk allowed vlan 60,120,130,150,190
 no shutdown
interface Port-channel1
 switchport trunk allowed vlan 60,120,130,150,190
end
write memory
```
