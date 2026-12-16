# hq-sw-fg

## Device basics

```
enable
configure terminal
hostname hq-sw-fg
username admin privilege 15 secret 123
enable secret 123
ip domain name hisn.com
crypto key generate rsa modulus 2048
ip ssh version 2
service timestamps log datetime msec localtime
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
vlan 51
 name FG-TRANSIT
interface Ethernet0/0
 description to FortiGate-1 port2
 switchport mode access
 switchport nonegotiate
 switchport access vlan 51
 no shutdown
interface Ethernet0/1
 description to FortiGate-2 port2
 switchport mode access
 switchport nonegotiate
 switchport access vlan 51
 no shutdown
interface Ethernet0/2
 description to hq-core1 e0/0
 switchport mode access
 switchport nonegotiate
 switchport access vlan 51
 no shutdown
interface Ethernet0/3
 description to hq-core2 e0/0
 switchport mode access
 switchport nonegotiate
 switchport access vlan 51
 no shutdown
interface Vlan51
 description MANAGEMENT
 ip address 192.168.3.12 255.255.255.248
 no shutdown
no ip routing
ip default-gateway 192.168.3.11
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
