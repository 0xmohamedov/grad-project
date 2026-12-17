# hq-acc1b

## Device basics

```
enable
configure terminal
hostname hq-acc1b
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
 ip address 192.168.2.149 255.255.255.240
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
vlan 100
 name IT-INFRA
vlan 110
 name SOC-NOC
interface Ethernet0/2
 description IT-PC-3-192.168.0.6
 switchport mode access
 switchport nonegotiate
 switchport access vlan 100
 no shutdown
interface Ethernet0/3
 description IT-PC-4-192.168.0.7
 switchport mode access
 switchport nonegotiate
 switchport access vlan 100
 no shutdown
interface Ethernet1/0
 description Threat-Hunter-192.168.0.70
 switchport mode access
 switchport nonegotiate
 switchport access vlan 110
 no shutdown
interface Ethernet1/1
 description Insider-PC-192.168.0.71
 switchport mode access
 switchport nonegotiate
 switchport access vlan 110
 no shutdown
end
```

## Trunks

```
configure terminal
interface Ethernet0/0
 description to hq-dist1 e1/0
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk allowed vlan 90,100,110
 no shutdown
interface Ethernet0/1
 description to hq-dist2 e1/0
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk allowed vlan 90,100,110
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
interface Ethernet1/1
 spanning-tree portfast
end
```
