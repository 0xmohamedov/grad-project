# hq-core1

Paste each block into the switch CLI in order. Lines starting with `!` are comments; IOS ignores them.

## Device basics

```
! Enter privileged EXEC mode
enable
! Enter global configuration mode
configure terminal
! Name this switch hq-core1
hostname hq-core1
! Local admin user admin, full rights (privilege 15), password 123
username admin privilege 15 secret 123
! Password for privileged (enable) mode: 123
enable secret 123
! Stop the switch from treating typos as hostnames to resolve
no ip domain lookup
! Domain name hisn.com (needed to create the SSH key)
ip domain name hisn.com
! Create a 2048-bit RSA key so SSH can work
crypto key generate rsa modulus 2048
! Add date and time (with milliseconds) to every log message
service timestamps log datetime msec localtime
! Console line settings
line con 0
 ! Stop log messages from breaking the line you are typing
 logging synchronous
! Remote access (SSH) lines settings
line vty 0 4
 ! Allow SSH only on remote lines (no Telnet)
 transport input ssh
 ! Log in with the local username and password
 login local
! Leave configuration mode, back to privileged EXEC
end
```

## Port descriptions

```
! Enter global configuration mode
configure terminal
! Configure port Ethernet0/0
interface Ethernet0/0
 ! Label the port: to FortiGate-2
 description to FortiGate-2
! Configure port Ethernet0/1
interface Ethernet0/1
 ! Label the port: to hq-core2 e0/1
 description to hq-core2 e0/1
! Configure port Ethernet0/2
interface Ethernet0/2
 ! Label the port: to hq-dist1 e0/0
 description to hq-dist1 e0/0
! Configure port Ethernet0/3
interface Ethernet0/3
 ! Label the port: to hq-dist2 e0/0
 description to hq-dist2 e0/0
! Configure port Ethernet1/0
interface Ethernet1/0
 ! Label the port: to hq-dist3 e0/0
 description to hq-dist3 e0/0
! Configure port Ethernet1/1
interface Ethernet1/1
 ! Label the port: to hq-dist4 e0/0
 description to hq-dist4 e0/0
! Configure port Ethernet1/2
interface Ethernet1/2
 ! Label the port: to sw-fw e0/2
 description to sw-fw e0/2
! Leave configuration mode, back to privileged EXEC
end
```
