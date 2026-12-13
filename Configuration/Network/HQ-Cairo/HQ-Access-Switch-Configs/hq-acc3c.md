# hq-acc3c

Paste each block into the switch CLI in order.

## Device basics

```
enable
configure terminal
hostname hq-acc3c
username admin privilege 15 secret 123
enable secret 123
ip domain name hisn.com
crypto key generate rsa modulus 2048
service timestamps log datetime msec localtime
vlan 10
 name OOB-MGMT
interface Ethernet1/3
 description OOB-MGMT to sw-oob
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 no shutdown
interface Vlan10
 description OOB-MGMT
 ip address 192.168.2.78 255.255.255.224
 no shutdown
no ip routing
ip default-gateway 192.168.2.65
ntp server 192.168.2.130
logging host 192.168.2.102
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
interface Ethernet0/2
 description Loan-Officer-1-192.168.1.68
 switchport mode access
 switchport access vlan 160
 no shutdown
interface Ethernet0/3
 description Loan-Officer-2-192.168.1.69
 switchport mode access
 switchport access vlan 160
 no shutdown
interface Ethernet1/0
 description Credit-Analyst-192.168.1.70
 switchport mode access
 switchport access vlan 160
 no shutdown
interface Ethernet1/1
 description Risk-PC-2-192.168.1.133
 switchport mode access
 switchport access vlan 170
 no shutdown
end
```

## Trunks

```
configure terminal
interface Ethernet0/0
 description to hq-dist3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 150,160,170
 no shutdown
interface Ethernet0/1
 description to hq-dist4
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 150,160,170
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
