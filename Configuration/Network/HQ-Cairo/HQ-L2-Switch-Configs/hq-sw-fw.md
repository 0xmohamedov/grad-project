# hq-sw-fw

Paste each block into the switch CLI in order.

## Device basics

```
enable
configure terminal
hostname hq-sw-fw
username admin privilege 15 secret 123
enable secret 123
ip domain name hisn.com
crypto key generate rsa modulus 2048
service timestamps log datetime msec localtime
vlan 50
 name FW-TRANSIT
interface Vlan50
 description MANAGEMENT
 ip address 192.168.3.4 255.255.255.240
 no shutdown
no ip routing
ip default-gateway 192.168.3.1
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
interface Ethernet0/0
 description to PA-1 eth1/3
 switchport mode access
 switchport access vlan 50
 no shutdown
interface Ethernet0/1
 description to PA-2 eth1/3
 switchport mode access
 switchport access vlan 50
 no shutdown
interface Ethernet0/2
 description to hq-core1 e1/2
 switchport mode access
 switchport access vlan 50
 no shutdown
interface Ethernet0/3
 description to hq-core2 e1/2
 switchport mode access
 switchport access vlan 50
 no shutdown
end
```

## Spanning-tree

```
configure terminal
spanning-tree mode rapid-pvst
spanning-tree extend system-id
interface Ethernet0/0
 spanning-tree portfast
interface Ethernet0/1
 spanning-tree portfast
interface Ethernet0/2
 spanning-tree portfast
interface Ethernet0/3
 spanning-tree portfast
end
```
