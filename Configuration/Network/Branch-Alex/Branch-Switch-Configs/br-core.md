# br-core

Paste each block into the switch CLI in order.

## Device basics

```
enable
configure terminal
hostname br-core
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

## Port descriptions

```
configure terminal
interface Ethernet0/0
 description to br-sw-fg e0/2
interface Ethernet0/2
 description to br-dist1 e0/0
interface Ethernet0/3
 description to br-dist2 e0/0
interface Ethernet2/0
 description OOB-MGMT to br-sw-oob
end
```
