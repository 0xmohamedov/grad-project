# hq-dist4

## Device basics

```
enable
configure terminal
hostname hq-dist4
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

## VLANs + access ports

```
configure terminal
vtp mode transparent
vlan 140
 name RETAIL-OPS
vlan 150
 name LOANS-CREDIT
vlan 160
 name RISK-COMPLIANCE
vlan 170
 name CALL-CENTER
vlan 180
 name CUSTOMER-SERVICE
end
```

## Trunks

```
configure terminal
interface Ethernet0/0
 description to hq-core1 e1/1 (routed link, step 9)
 shutdown
interface Ethernet0/1
 description to hq-core2 e1/1 (routed link, step 9)
 shutdown
interface Ethernet0/2
 description Po1 member to hq-dist3 e0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 duplex full
 channel-group 1 mode active
 no shutdown
interface Port-channel1
 description LACP Po1 to hq-dist3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 140,150,160,170,180
interface Ethernet0/3
 description to hq-acc3a e0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk allowed vlan 140,150,160
 no shutdown
interface Ethernet1/0
 description to hq-acc3b e0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk allowed vlan 140,150,160
 no shutdown
interface Ethernet1/1
 description to hq-acc3c e0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk allowed vlan 140,150,160
 no shutdown
interface Ethernet1/2
 description to hq-acc4a e0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk allowed vlan 170,180
 no shutdown
interface Ethernet1/3
 description to hq-acc4b e0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk allowed vlan 170,180
 no shutdown
end
```

## Spanning-tree

```
configure terminal
spanning-tree mode rapid-pvst
spanning-tree extend system-id
spanning-tree vlan 140,150,160,170,180 root secondary
end
```

## Enable Inter-VLAN interfaces

```
configure terminal
ip routing
interface Vlan140
 description RETAIL-OPS
 ip address 192.168.1.3 255.255.255.192
 no shutdown
interface Vlan150
 description LOANS-CREDIT
 ip address 192.168.1.67 255.255.255.192
 no shutdown
interface Vlan160
 description RISK-COMPLIANCE
 ip address 192.168.1.131 255.255.255.192
 no shutdown
interface Vlan170
 description CALL-CENTER
 ip address 192.168.1.195 255.255.255.192
 no shutdown
interface Vlan180
 description CUSTOMER-SERVICE
 ip address 192.168.2.3 255.255.255.192
 no shutdown
end
```

## Dhcp

```
configure terminal
interface Vlan140
 ip helper-address 192.168.2.132
interface Vlan150
 ip helper-address 192.168.2.132
interface Vlan160
 ip helper-address 192.168.2.132
interface Vlan170
 ip helper-address 192.168.2.132
interface Vlan180
 ip helper-address 192.168.2.132
end
```
