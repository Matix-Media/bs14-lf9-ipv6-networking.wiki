# Basic Configuration

Initial setup steps for all routers (Cisco ISR4331) and switches (Cisco Catalyst 3650).

---

## 1. Hostname & Banner

```ios
enable
configure terminal

! Set Hostname (Example for Hamburg)
hostname RT-HH-01

! Set warning message
banner motd #
============================================================
  AUTHORIZED ACCESS ONLY - B@ltic Networks
  Unauthorized access will be prosecuted!
============================================================
#
```

---

## 2. Passwords & Console Security

```ios
! Set encrypted enable password
enable secret Str3amline!

! Secure console port
line console 0
 password Consol3!
 login
 logging synchronous
 exit

! Encrypt all cleartext passwords in config file
service password-encryption
```

---

## 3. SSH Configuration

```ios
! Set domain name (required for RSA keys)
ip domain-name baltic-networks.de

! Local admin user
username admin secret Adm1n!Secure

! Generate RSA keys
crypto key generate rsa modulus 2048

! Enforce SSH version 2 and block Telnet
ip ssh version 2
line vty 0 4
 transport input ssh
 login local
 exit
```

---

## 4. Enable IPv6 Routing

This command is **mandatory** on all routers and Layer 3 switches. Without it, the devices will not forward IPv6 packets.

```ios
ipv6 unicast-routing
```

---

## 5. Interface Configuration (WAN Links)

Example configuration of serial interfaces and the LAN interface on `RT-HH-01`:

```ios
! Serial interface to RT-HL-01
interface Serial0/1/0
 description WAN link to RT-HL-01
 ipv6 address fd00::1:1/64
 no shutdown

! Serial interface to RT-B-01
interface Serial0/1/1
 description WAN link to RT-B-01
 ipv6 address fd00::2:1/64
 no shutdown

! Serial interface to RT-M-01
interface Serial0/2/0
 description WAN link to RT-M-01
 ipv6 address fd00::3:1/64
 no shutdown

! Physical LAN interface connected to the switch
interface GigabitEthernet0/0
 description Trunk connection to SW-HH-01
 no shutdown
```

---

## 6. Switch Default Route

Configure a default route on all switches so they can be managed via SSH from other subnets:

```ios
! Configure on switch (Example for Hamburg)
ipv6 route ::/0 2001:db8:1:10::1
```
*Note: `2001:db8:1:10::1` is the IPv6 address of the router's LAN subinterface (the gateway).*
