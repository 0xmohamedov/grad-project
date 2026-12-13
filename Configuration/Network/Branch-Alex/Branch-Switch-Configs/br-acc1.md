# br-acc1

Paste each block into the switch CLI in order.

## Device basics

```
enable
configure terminal
hostname br-acc1
username admin privilege 15 secret 123
enable secret 123
no ip domain lookup
ip domain name hisn.com
crypto key generate rsa modulus 2048
service timestamps log datetime msec localtime
vlan 10
 name OOB-MGMT
interface Ethernet3/3
 description OOB-MGMT to br-sw-oob
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 no shutdown
interface Vlan10
 description OOB-MGMT
 ip address 192.168.4.68 255.255.255.240
 no shutdown
no ip routing
ip default-gateway 192.168.4.72
ntp server 192.168.2.130
logging host 192.168.2.102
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
interface Ethernet0/2
 description Mgr-PC-1-192.168.4.116
 switchport mode access
 switchport access vlan 120
 no shutdown
interface Ethernet0/3
 description Mgr-PC-2-192.168.4.117
 switchport mode access
 switchport access vlan 120
 no shutdown
interface Ethernet1/0
 description Ops-PC-1-192.168.4.132
 switchport mode access
 switchport access vlan 130
 no shutdown
interface Ethernet1/1
 description Ops-PC-2-192.168.4.133
 switchport mode access
 switchport access vlan 130
 no shutdown
interface Ethernet1/2
 description Ops-PC-3-192.168.4.134
 switchport mode access
 switchport access vlan 130
 no shutdown
interface Ethernet1/3
 description ATM-1-192.168.4.100
 switchport mode access
 switchport access vlan 60
 no shutdown
interface Ethernet2/0
 description ATM-2-192.168.4.101
 switchport mode access
 switchport access vlan 60
 no shutdown
interface Ethernet2/1
 description ITM-192.168.4.102
 switchport mode access
 switchport access vlan 60
 no shutdown
end
```

## Trunks

```
configure terminal
interface Ethernet0/0
 description to br-dist1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 60,120,130
 no shutdown
interface Ethernet0/1
 description to br-dist2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 60,120,130
 no shutdown
end
```

## Spanning-tree

```
configure terminal
spanning-tree mode rapid-pvst
spanning-tree extend system-id
interface Ethernet0/2
 spanning-tree portfast
interface Ethernet0/3
 spanning-tree portfast
interface Ethernet1/0
 spanning-tree portfast
interface Ethernet1/1
 spanning-tree portfast
interface Ethernet1/2
 spanning-tree portfast
interface Ethernet1/3
 spanning-tree portfast
interface Ethernet2/0
 spanning-tree portfast
interface Ethernet2/1
 spanning-tree portfast
end
```
