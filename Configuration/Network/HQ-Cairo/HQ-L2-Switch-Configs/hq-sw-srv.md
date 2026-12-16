# hq-sw-srv

## Device basics

```
enable
configure terminal
hostname hq-sw-srv
username admin privilege 15 secret 123
enable secret 123
ip domain name hisn.com
crypto key generate rsa modulus 2048
ip ssh version 2
service timestamps log datetime msec localtime
vlan 10
 name OOB-MGMT
interface Ethernet1/3
 description OOB-MGMT to sw-oob
 switchport mode access
 switchport nonegotiate
 switchport access vlan 10
 spanning-tree portfast
 no shutdown
interface Vlan10
 description OOB-MGMT
 ip address 192.168.2.81 255.255.255.224
 no shutdown
no ip routing
ip default-gateway 192.168.2.65
ntp server 192.168.2.130
logging host 192.168.2.101
line con 0
 logging synchronous
line vty 0 4
 transport input ssh
 login local
service password-encryption
ip ssh time-out 60
ip ssh authentication-retries 3
line con 0
 exec-timeout 10 0
line vty 0 4
 exec-timeout 10 0
end
```

## VLANs + access ports

```
configure terminal
vtp mode transparent
vlan 30
 name SERVERS
interface Ethernet0/0
 description AD-DC-192.168.2.130
 switchport mode access
 switchport nonegotiate
 switchport access vlan 30
 no shutdown
interface Ethernet0/1
 description File-Server-192.168.2.131
 switchport mode access
 switchport nonegotiate
 switchport access vlan 30
 no shutdown
interface Ethernet0/2
 description DHCP-DNS-192.168.2.132
 switchport mode access
 switchport nonegotiate
 switchport access vlan 30
 no shutdown
interface Ethernet1/0
 description to PA-1 eth1/1
 switchport mode access
 switchport nonegotiate
 switchport access vlan 30
 no shutdown
interface Ethernet1/1
 description to PA-2 eth1/1
 switchport mode access
 switchport nonegotiate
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
interface Ethernet1/0
 spanning-tree portfast
interface Ethernet1/1
 spanning-tree portfast
end
```
