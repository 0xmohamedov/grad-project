# hq-sw-mgmt

## Device basics

```
enable
configure terminal
hostname hq-sw-mgmt
username admin privilege 15 secret 123
enable secret 123
ip domain name hisn.com
crypto key generate rsa modulus 2048
ip ssh version 2
service timestamps log datetime msec localtime
vlan 10
 name OOB-MGMT
interface Ethernet1/3
 description OOB-MGMT to sw-oob
 switchport mode access
 switchport nonegotiate
 switchport access vlan 10
 spanning-tree portfast
 no shutdown
interface Vlan10
 description OOB-MGMT
 ip address 192.168.2.82 255.255.255.224
 no shutdown
no ip routing
ip default-gateway 192.168.2.65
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
vlan 20
 name SEC-MGMT-SERVERS
interface Ethernet0/0
 description ClearPass-NAC-192.168.2.98
 switchport mode access
 switchport nonegotiate
 switchport access vlan 20
 no shutdown
interface Ethernet0/1
 description Splunk-SOAR-192.168.2.99
 switchport mode access
 switchport nonegotiate
 switchport access vlan 20
 no shutdown
interface Ethernet0/2
 description EDR-Management-192.168.2.100
 switchport mode access
 switchport nonegotiate
 switchport access vlan 20
 no shutdown
interface Ethernet0/3
 description Splunk-HF-Deployment-Server-192.168.2.101
 switchport mode access
 switchport nonegotiate
 switchport access vlan 20
 no shutdown
interface Ethernet1/0
 description to PA-1 eth1/4
 switchport mode access
 switchport nonegotiate
 switchport access vlan 20
 no shutdown
interface Ethernet1/1
 description to PA-2 eth1/4
 switchport mode access
 switchport nonegotiate
 switchport access vlan 20
 no shutdown
interface Ethernet1/2
 description TheHive-192.168.2.102
 switchport mode access
 switchport nonegotiate
 switchport access vlan 20
 no shutdown
interface Ethernet2/0
 description FortiManager-192.168.2.103
 switchport mode access
 switchport nonegotiate
 switchport access vlan 20
 no shutdown
interface Ethernet2/1
 description FortiAnalyzer-192.168.2.104
 switchport mode access
 switchport nonegotiate
 switchport access vlan 20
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
interface Ethernet1/0
 spanning-tree portfast
interface Ethernet1/1
 spanning-tree portfast
interface Ethernet1/2
 spanning-tree portfast
interface Ethernet2/0
 spanning-tree portfast
interface Ethernet2/1
 spanning-tree portfast
end
```
