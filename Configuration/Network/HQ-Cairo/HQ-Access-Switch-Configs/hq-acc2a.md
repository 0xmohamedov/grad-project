# hq-acc2a

## Device basics

```
enable
configure terminal
hostname hq-acc2a
username admin privilege 15 secret 123
enable secret 123
ip domain name hisn.com
crypto key generate rsa modulus 2048
ip ssh version 2
service timestamps log datetime msec localtime
vlan 90
 name NET-MGMT
interface Vlan90
 description IN-BAND-MGMT
 ip address 192.168.2.150 255.255.255.240
 no shutdown
no ip routing
ip default-gateway 192.168.2.145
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
vlan 90
 name NET-MGMT
vlan 120
 name HR-ADMIN
vlan 130
 name FIN-TREASURY
interface Ethernet0/2
 description HR-PC-1-192.168.0.196
 switchport mode access
 switchport nonegotiate
 switchport access vlan 120
 no shutdown
interface Ethernet0/3
 description Treasury-PC-1-192.168.0.132
 switchport mode access
 switchport nonegotiate
 switchport access vlan 130
 no shutdown
interface Ethernet1/0
 description Treasury-PC-2-192.168.0.133
 switchport mode access
 switchport nonegotiate
 switchport access vlan 130
 no shutdown
end
```

## Trunks

```
configure terminal
interface Ethernet0/0
 description to hq-dist1 e1/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk allowed vlan 90,120,130
 no shutdown
interface Ethernet0/1
 description to hq-dist2 e1/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk allowed vlan 90,120,130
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
end
```
