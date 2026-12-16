# br-sw-edge

## Device basics

```
enable
configure terminal
hostname br-sw-edge
username admin privilege 15 secret 123
enable secret 123
ip domain name hisn.com
crypto key generate rsa modulus 2048
ip ssh version 2
service timestamps log datetime msec localtime
ntp server 192.168.2.130
logging host 192.168.4.117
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
vlan 910
 name WAN
interface Ethernet0/0
 description to FGB-1 port4
 switchport mode access
 switchport nonegotiate
 switchport access vlan 910
 no shutdown
interface Ethernet0/1
 description to FGB-2 port4
 switchport mode access
 switchport nonegotiate
 switchport access vlan 910
 no shutdown
interface Ethernet0/2
 description to ISP-R3 e0/0
 switchport mode access
 switchport nonegotiate
 switchport access vlan 910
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
end
```
