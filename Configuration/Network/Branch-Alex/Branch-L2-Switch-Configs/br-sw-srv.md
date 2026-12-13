# br-sw-srv

Paste each block into the switch CLI in order.

## Device basics

```
enable
configure terminal
hostname br-sw-srv
username admin privilege 15 secret 123
enable secret 123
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
 ip address 192.168.4.70 255.255.255.240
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
vlan 30
 name BRANCH-SERVERS
interface Ethernet0/0
 description to br-core e0/1 (gateway 192.168.4.81)
 switchport mode access
 switchport access vlan 30
 no shutdown
interface Ethernet0/1
 description AD-RODC-192.168.4.82
 switchport mode access
 switchport access vlan 30
 no shutdown
interface Ethernet0/2
 description DHCP-DNS-192.168.4.83
 switchport mode access
 switchport access vlan 30
 no shutdown
interface Ethernet0/3
 description Backup-NAS-192.168.4.84
 switchport mode access
 switchport access vlan 30
 no shutdown
interface Ethernet1/0
 description Splunk-Heavy-Fwd-192.168.4.85
 switchport mode access
 switchport access vlan 30
 no shutdown
interface Ethernet1/1
 description EDR-Relay-192.168.4.86
 switchport mode access
 switchport access vlan 30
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
end
```
