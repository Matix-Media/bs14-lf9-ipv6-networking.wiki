# Basic Configuration

Initial configuration steps to be executed on **ALL 4 routers (Cisco ISR4331)** and **ALL 4 switches (Cisco Catalyst 3650)** before configuring specific routing or services.

---

## 1. Hostname & Banner

Configure the hostname and a login warning banner (MOTD) on all devices:

```ios
enable
configure terminal

! Set Hostname (Example for RT-HH-01)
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

Secure local console access and enable secret privileges:

```ios
! Set encrypted enable password
enable secret Str3amline!

! Secure console port
line console 0
 password Consol3!
 login
 logging synchronous
 exit

! Configure virtual terminal lines (SSH only, no Telnet)
line vty 0 4
 transport input ssh
 login local
 exit

! Encrypt all cleartext passwords in config file
service password-encryption
```

---

## 3. SSH Configuration

Set up secure shell (SSH) access:

```ios
! Set domain name (required for RSA keys)
ip domain-name baltic-networks.de

! Local admin user
username admin secret Adm1n!Secure

! Generate RSA keys (2048-bit modulus is required for SSH v2)
crypto key generate rsa modulus 2048

! Enforce SSH version 2
ip ssh version 2
```

> [!TIP]
> **SSH Verification:** Test SSH access from a client PC or another router:
> `ssh -l admin 2001:db8:1:10::1` (Password: `Adm1n!Secure`).
> If the connection closes immediately after connecting, ensure `login local` is correctly configured on the target's VTY lines.

---

## 4. Enable IPv6 Routing

This command is **mandatory** on all routers and Layer 3 switches. Without it, the devices will not forward IPv6 packets.

```ios
ipv6 unicast-routing
```

---

## 5. Physical LAN Interface Preparation

Prepare the physical router interface that connects to the switch (no IP is assigned to the physical interface in a Router-on-a-Stick setup; it is only turned on):

```ios
! physical LAN interface
interface GigabitEthernet0/0/0
 description Trunk to SW-HH-01
 no shutdown
```

> [!IMPORTANT]
> **Interface Naming:** The Cisco ISR4331 routers in Packet Tracer use the three-level interface naming convention `GigabitEthernet0/0/0`, not `GigabitEthernet0/0`. If you see a `%Invalid interface type and number` error, run `show ip interface brief` to check the exact names of your interfaces.
