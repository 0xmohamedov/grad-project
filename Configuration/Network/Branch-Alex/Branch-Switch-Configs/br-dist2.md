# br-dist2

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
 name SELF-SERVICE-PCI
vlan 120
 name BRANCH-HR
vlan 130
 name BACK-OFFICE
vlan 140
 name TELLERS
vlan 180
 name CUSTOMER-SERVICE
vlan 92
 name NET-MGMT
end
```

## Trunks

```
configure terminal
interface Ethernet0/0
 description to br-core e0/3 (routed link, step 9)
 shutdown
interface Ethernet0/1
 description Po1 member to br-dist1 e0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 duplex full
 channel-group 1 mode active
 no shutdown
interface Port-channel1
 description LACP Po1 to br-dist1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 60,92,120,130,140,180
interface Ethernet0/2
 description to br-acc1 e0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 60,92,120,130
 no shutdown
interface Ethernet0/3
 description to br-acc2 e0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 92,140,180
 no shutdown
end
```

## Spanning-tree

```
configure terminal
spanning-tree mode rapid-pvst
spanning-tree extend system-id
spanning-tree vlan 60,92,120,130,140,180 root secondary
end
```

## Enable Inter-VLAN interfaces

```
configure terminal
ip routing
interface Vlan60
 description SELF-SERVICE-PCI
 ip address 192.168.4.123 255.255.255.248
 no shutdown
interface Vlan120
 description BRANCH-HR
 ip address 192.168.4.83 255.255.255.240
 no shutdown
interface Vlan130
 description BACK-OFFICE
 ip address 192.168.4.99 255.255.255.240
 no shutdown
interface Vlan140
 description TELLERS
 ip address 192.168.4.3 255.255.255.224
 no shutdown
interface Vlan180
 description CUSTOMER-SERVICE
 ip address 192.168.4.35 255.255.255.224
 no shutdown
interface Vlan92
 description IN-BAND-MGMT
 ip address 192.168.4.163 255.255.255.248
 no shutdown
end
```

## Dhcp

```
configure terminal
interface Vlan120
 ip helper-address 192.168.4.115
interface Vlan130
 ip helper-address 192.168.4.115
interface Vlan140
 ip helper-address 192.168.4.115
interface Vlan180
 ip helper-address 192.168.4.115
end
```
