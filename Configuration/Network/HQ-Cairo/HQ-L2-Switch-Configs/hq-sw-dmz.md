# hq-sw-dmz

Paste each block into the switch CLI in order.

## Device basics

```
enable
configure terminal
hostname hq-sw-dmz
username admin privilege 15 secret 123
enable secret 123
ip domain name hisn.com
crypto key generate rsa modulus 2048
service timestamps log datetime msec localtime
vlan 10
 name OOB-MGMT
interface Ethernet1/3
 description OOB-MGMT to sw-oob
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 no shutdown
interface Vlan10
 description OOB-MGMT
 ip address 192.168.2.83 255.255.255.224
 no shutdown
no ip routing
ip default-gateway 192.168.2.65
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
vlan 40
 name DMZ
interface Ethernet0/0
 description to FortiGate-1 (DMZ, VIP 192.168.2.161)
 switchport mode access
 switchport access vlan 40
 no shutdown
interface Ethernet0/1
 description to FortiGate-2 (DMZ, HA)
 switchport mode access
 switchport access vlan 40
 no shutdown
interface Ethernet0/2
 description Web-01-192.168.2.165
 switchport mode access
 switchport access vlan 40
 no shutdown
interface Ethernet0/3
 description Honeypot-192.168.2.167
 switchport mode access
 switchport access vlan 40
 no shutdown
interface Ethernet1/0
 description F5-BIG-IP-1-192.168.2.164
 switchport mode access
 switchport access vlan 40
 no shutdown
interface Ethernet1/1
 description Web-02-192.168.2.166
 switchport mode access
 switchport access vlan 40
 no shutdown
interface Ethernet1/2
 description Public-DNS-192.168.2.168
 switchport mode access
 switchport access vlan 40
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
interface Ethernet1/0
 spanning-tree portfast
interface Ethernet1/1
 spanning-tree portfast
interface Ethernet1/2
 spanning-tree portfast
end
```
