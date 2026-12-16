# sw-edge

## Device basics

```
enable
configure terminal
hostname sw-edge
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
vlan 10
 name OOB-MGMT
interface Vlan10
 description OOB-MGMT
 ip address 192.168.2.88 255.255.255.224
 no shutdown
no ip routing
ip default-gateway 192.168.2.65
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
vlan 10
 name OOB-MGMT
vlan 900
 name EVE-MGMT
vlan 910
 name WAN
interface Ethernet0/2
 description to ISP-R1 e0/0 (WAN VLAN 910)
 switchport mode access
 switchport nonegotiate
 switchport access vlan 910
 no shutdown
end
```

## Trunks

```
configure terminal
interface Ethernet0/0
 description to FortiGate-1 port4 (10,900,910)
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk allowed vlan 10,900,910
 no shutdown
interface Ethernet0/1
 description to FortiGate-2 port4 (10,900,910)
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk allowed vlan 10,900,910
 no shutdown
interface Ethernet0/3
 description to sw-oob e0/1 (10,900)
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk allowed vlan 10,900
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
end
```
