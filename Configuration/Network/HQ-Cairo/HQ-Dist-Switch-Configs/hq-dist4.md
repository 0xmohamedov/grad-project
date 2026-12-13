# hq-dist4

Paste each block into the switch CLI in order.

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
vlan 150
 name RETAIL-OPS
vlan 160
 name LOANS-CREDIT
vlan 170
 name RISK-COMPLIANCE
vlan 180
 name CALL-CENTER
vlan 190
 name CUSTOMER-SERVICE
end
```

## Enable Inter-VLAN interfaces

```
configure terminal
ip routing
interface Vlan150
 description RETAIL-OPS
 ip address 192.168.1.3 255.255.255.192
 no shutdown
interface Vlan160
 description LOANS-CREDIT
 ip address 192.168.1.67 255.255.255.192
 no shutdown
interface Vlan170
 description RISK-COMPLIANCE
 ip address 192.168.1.131 255.255.255.192
 no shutdown
interface Vlan180
 description CALL-CENTER
 ip address 192.168.1.195 255.255.255.192
 no shutdown
interface Vlan190
 description CUSTOMER-SERVICE
 ip address 192.168.2.3 255.255.255.192
 no shutdown
end
```

## Trunks

```
configure terminal
interface Ethernet0/2
 description Po1 member to hq-dist3 e0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 1 mode active
 no shutdown
interface Port-channel1
 description LACP Po1 to hq-dist3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 150,160,170,180,190
interface Ethernet0/3
 description to hq-acc3a e0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 150,160,170
 no shutdown
interface Ethernet1/0
 description to hq-acc3b e0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 150,160,170
 no shutdown
interface Ethernet1/1
 description to hq-acc3c e0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 150,160,170
 no shutdown
interface Ethernet1/2
 description to hq-acc4a e0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 180,190
 no shutdown
interface Ethernet1/3
 description to hq-acc4b e0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 180,190
 no shutdown
end
```

## Spanning-tree

```
configure terminal
spanning-tree mode rapid-pvst
spanning-tree extend system-id
spanning-tree vlan 150,160,170,180,190 root secondary
end
```

## Dhcp

```
configure terminal
interface Vlan150
 ip helper-address 192.168.2.132
interface Vlan160
 ip helper-address 192.168.2.132
interface Vlan170
 ip helper-address 192.168.2.132
interface Vlan180
 ip helper-address 192.168.2.132
interface Vlan190
 ip helper-address 192.168.2.132
end
```

## Verify

```
write memory
show etherchannel summary
show interfaces trunk
show spanning-tree root
show cdp neighbors
```

## Fixes applied during testing (core links are shut down to avoid stp problems until routing: configure "no switchport" + IP before "no shutdown")
```
configure terminal
interface range Ethernet0/0 - 1
 description to core (routed link, routing task)
 shutdown
interface Ethernet0/2
 shutdown
 duplex full
 switchport trunk allowed vlan 150,160,170,180,190
 no shutdown
interface Port-channel1
 switchport trunk allowed vlan 150,160,170,180,190
end
write memory
```
