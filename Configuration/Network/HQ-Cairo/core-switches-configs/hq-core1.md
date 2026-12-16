# hq-core1

Paste each block into the switch CLI in order.

## Device basics

```
enable
configure terminal
hostname hq-core1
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
 description to hq-sw-fg e0/2
interface Ethernet0/1
 description to hq-core2 e0/1
interface Ethernet0/2
 description to hq-dist1 e0/0
interface Ethernet0/3
 description to hq-dist2 e0/0
interface Ethernet1/0
 description to hq-dist3 e0/0
interface Ethernet1/1
 description to hq-dist4 e0/0
interface Ethernet1/2
 description to hq-sw-fw e0/2
interface Ethernet2/0
 description OOB-MGMT to sw-oob
end
```
