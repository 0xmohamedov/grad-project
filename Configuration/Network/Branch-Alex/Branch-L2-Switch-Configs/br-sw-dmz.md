# br-sw-dmz

## Device basics

```
enable
configure terminal
hostname br-sw-dmz
username admin privilege 15 secret 123
enable secret 123
ip domain name hisn.com
crypto key generate rsa modulus 2048
ip ssh version 2
service timestamps log datetime msec localtime
interface Vlan40
 description IN-BAND-MGMT
 ip address 192.168.4.132 255.255.255.248
 no shutdown
no ip routing
ip default-gateway 192.168.4.129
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
vlan 40
 name BRANCH-DMZ
interface Ethernet0/0
 description to FGB-1 port1
 switchport mode access
 switchport nonegotiate
 switchport access vlan 40
 no shutdown
interface Ethernet0/1
 description Honeypot-192.168.4.131
 switchport mode access
 switchport nonegotiate
 switchport access vlan 40
 no shutdown
interface Ethernet0/2
 description Branch-Web-App-192.168.4.130
 switchport mode access
 switchport nonegotiate
 switchport access vlan 40
 no shutdown
interface Ethernet0/3
 description to FGB-2 port1
 switchport mode access
 switchport nonegotiate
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
end
```
