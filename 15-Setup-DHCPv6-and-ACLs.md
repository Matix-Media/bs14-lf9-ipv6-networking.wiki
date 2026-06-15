# DHCPv6 & Access Control Lists (ACLs)

IP address allocation settings (SLAAC + Stateless DHCPv6 and Stateful DHCPv6) and network security filters (SSH restrictions, Web Server access, and ICMPv6 control).

---

## 1. Address Assignment (DHCPv6)

We use two primary configuration modes. Stateless DHCPv6 (SLAAC + DHCPv6 Server) is the default across all sites. Stateful DHCPv6 is configured specifically for Hamburg VLAN 10.

### MUST – SLAAC with DHCPv6 Server (All Sites)

Clients generate their own IP address via SLAAC, but request metadata (DNS Server and Domain Name) from the local router's DHCPv6 pool.

#### RT-HH-01 (Hamburg)
```ios
ipv6 dhcp pool HH-V10-POOL
 dns-server 2001:db8:3:50::10
 domain-name streamline.de

ipv6 dhcp pool HH-V20-POOL
 dns-server 2001:db8:3:50::10
 domain-name streamline.de

interface GigabitEthernet0/0/0.10
 ipv6 nd other-config-flag
 ipv6 dhcp server HH-V10-POOL

interface GigabitEthernet0/0/0.20
 ipv6 nd other-config-flag
 ipv6 dhcp server HH-V20-POOL
```

#### RT-HL-01 (Lübeck)
```ios
ipv6 dhcp pool HL-V30-POOL
 dns-server 2001:db8:3:50::10
 domain-name streamline.de

ipv6 dhcp pool HL-V40-POOL
 dns-server 2001:db8:3:50::10
 domain-name streamline.de

interface GigabitEthernet0/0/0.30
 ipv6 nd other-config-flag
 ipv6 dhcp server HL-V30-POOL

interface GigabitEthernet0/0/0.40
 ipv6 nd other-config-flag
 ipv6 dhcp server HL-V40-POOL
```

#### RT-B-01 (Berlin)
```ios
ipv6 dhcp pool B-V50-POOL
 dns-server 2001:db8:3:50::10
 domain-name streamline.de

interface GigabitEthernet0/0/0.50
 ipv6 nd other-config-flag
 ipv6 dhcp server B-V50-POOL
```

#### RT-M-01 (Munich)
```ios
ipv6 dhcp pool M-V60-POOL
 dns-server 2001:db8:3:50::10
 domain-name streamline.de

interface GigabitEthernet0/0/0.60
 ipv6 nd other-config-flag
 ipv6 dhcp server M-V60-POOL
```

---

### SHOULD – Stateful DHCPv6 (Hamburg VLAN 10 Only)

For administration and auditing, configure Stateful DHCPv6 on Hamburg's VLAN 10 so the router assigns client IPs dynamically.

> [!WARNING]
> Do not leave both pools active on the same interface. You must remove the previous stateless configuration using the `no` command first:

```ios
! 1. Remove the old stateless server
interface GigabitEthernet0/0/0.10
 no ipv6 dhcp server HH-V10-POOL
 no ipv6 nd other-config-flag

! 2. Create the stateful pool
ipv6 dhcp pool HH-V10-STATEFUL
 address prefix 2001:db8:1:10::/64 lifetime 86400 3600
 dns-server 2001:db8:3:50::10
 domain-name streamline.de
 exit

! 3. Bind the stateful pool and enable the M-Flag (managed-config)
interface GigabitEthernet0/0/0.10
 ipv6 nd managed-config-flag
 ipv6 dhcp server HH-V10-STATEFUL
```

---

## 2. Access Control Lists (ACLs)

IPv6 ACLs filter traffic based on source, destination, and port.

> [!IMPORTANT]
> Unlike IPv4, IPv6 ACLs do not have a default permit at the end for other traffic type—the last rule is always an implicit deny. You **must** add `permit ipv6 any any` at the end of every ACL to allow other traffic to pass.

### MUST 1 – SSH Restricted to Hamburg (All Routers & Switches)

SSH access to all devices' management lines (VTY) is restricted to the Hamburg network (`2001:db8:1::/48`).

```ios
ipv6 access-list RESTRICT-SSH
 remark SSH only from Hamburg allowed
 permit tcp 2001:db8:1::/48 any eq 22
 deny tcp any any eq 22
 permit ipv6 any any

! Apply to VTY lines
line vty 0 4
 ipv6 access-class RESTRICT-SSH in
```

### MUST 2 – Web Server Port Access Control

Configure access control for Web Servers: Hamburg is allowed HTTP and HTTPS, Lübeck is only allowed HTTPS (HTTP is blocked). Apply this on the Berlin router (`RT-B-01` for VLAN 50) and Munich router (`RT-M-01` for VLAN 60):

```ios
ipv6 access-list WEB-ACCESS
 remark Hamburg: HTTP and HTTPS allowed
 permit tcp 2001:db8:1::/48 any eq 80
 permit tcp 2001:db8:1::/48 any eq 443
 remark Luebeck: only HTTPS allowed
 deny tcp 2001:db8:2::/48 any eq 80
 permit tcp 2001:db8:2::/48 any eq 443
 remark Allow all other traffic
 permit ipv6 any any

! Apply inbound on the Berlin server subinterface
! RT-B-01:
interface GigabitEthernet0/0/0.50
 ipv6 traffic-filter WEB-ACCESS in

! Apply inbound on the Munich server subinterface
! RT-M-01:
interface GigabitEthernet0/0/0.60
 ipv6 traffic-filter WEB-ACCESS in
```

---

### SHOULD – ICMPv6 Traffic Control

Control ICMPv6 traffic while ensuring that Neighbor Discovery Protocol (NDP) is permitted:

```ios
ipv6 access-list ICMP-CONTROL
 permit icmp any any nd-na
 permit icmp any any nd-ns
 permit icmp 2001:db8:1::/48 any echo
 permit icmp any any echo-reply
 deny icmp any any
 permit ipv6 any any
```

> [!CAUTION]
> Never block Neighbor Discovery advertisement (`nd-na`) and solicitation (`nd-ns`) packets, as it will completely break IPv6 communication in the local network.
