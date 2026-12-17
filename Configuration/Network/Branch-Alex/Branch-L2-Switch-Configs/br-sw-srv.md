# br-sw-srv

## Device basics

```
enable
configure terminal
hostname br-sw-srv
username admin privilege 15 secret 123
enable secret 123
ip domain name hisn.com
crypto key generate rsa modulus 2048
ip ssh version 2
service timestamps log datetime msec localtime
vlan 93
 name BR-SRV-MGMT
interface Vlan93
 description IN-BAND-MGMT
 ip address 192.168.4.158 255.255.255.252
 no shutdown
no ip routing
ip default-gateway 192.168.4.157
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
vlan 30
 name BRANCH-SERVERS
vlan 93
 name BR-SRV-MGMT
interface Ethernet0/1
 description AD-RODC-192.168.4.114
 switchport mode access
 switchport nonegotiate
 switchport access vlan 30
 no shutdown
interface Ethernet0/2
 description DHCP-DNS-192.168.4.115
 switchport mode access
 switchport nonegotiate
 switchport access vlan 30
 no shutdown
interface Ethernet0/3
 description Backup-NAS-192.168.4.116
 switchport mode access
 switchport nonegotiate
 switchport access vlan 30
 no shutdown
interface Ethernet1/0
 description Splunk-Heavy-Fwd-192.168.4.117
 switchport mode access
 switchport nonegotiate
 switchport access vlan 30
 no shutdown
interface Ethernet1/1
 description EDR-Relay-192.168.4.118
 switchport mode access
 switchport nonegotiate
 switchport access vlan 30
 no shutdown
end
```

## Trunks

```
configure terminal
interface Ethernet0/0
 description to FGB-1 port5 (30,93)
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 30
 switchport trunk allowed vlan 30,93
 no shutdown
interface Ethernet1/3
 description to FGB-2 port5 (30,93)
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 30
 switchport trunk allowed vlan 30,93
 no shutdown
end
```

## Spanning-tree

```
configure terminal
spanning-tree mode rapid-pvst
spanning-tree extend system-id
interface Ethernet0/0
 spanning-tree portfast trunk
interface Ethernet0/1
 spanning-tree portfast
interface Ethernet0/2
 spanning-tree portfast
interface Ethernet0/3
 spanning-tree portfast
interface Ethernet1/0
 spanning-tree portfast
interface Ethernet1/1
 spanning-tree portfast
interface Ethernet1/3
 spanning-tree portfast trunk
end
```
