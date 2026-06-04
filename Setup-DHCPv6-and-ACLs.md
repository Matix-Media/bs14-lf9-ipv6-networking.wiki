# DHCPv6 & Access Control Lists (ACLs)

IP address allocation settings and network security filters.

---

## 1. Address Assignment (DHCPv6)

### SLAAC with Stateless DHCPv6 (Default at all sites)
Clients generate their own IP address using SLAAC. The DHCPv6 server only provides DNS server addresses and domain names.

```ios
! Create DHCPv6 Pool
ipv6 dhcp pool HH-VLAN10-POOL
 dns-server 2001:db8:3:50::10
 domain-name streamline.de
 exit

! Bind pool to interface and enable the O-Flag (other-config)
interface GigabitEthernet0/0.10
 ipv6 nd other-config-flag
 ipv6 dhcp server HH-VLAN10-POOL
 no ipv6 nd ra suppress
```

### Stateful DHCPv6 (Hamburg, VLAN 10)
The DHCPv6 server controls and assigns the full IP addresses to clients (similar to IPv4 DHCP).

```ios
! Create Stateful Pool
ipv6 dhcp pool HH-VLAN10-STATEFUL
 address prefix 2001:db8:1:10::/64 lifetime 86400 3600
 dns-server 2001:db8:3:50::10
 domain-name streamline.de
 exit

! Bind pool to interface and enable the M-Flag (managed-config)
interface GigabitEthernet0/0.10
 ipv6 nd managed-config-flag
 ipv6 dhcp server HH-VLAN10-STATEFUL
 no ipv6 nd ra suppress
```

### DHCPv6 Relay (Documentation only due to Packet Tracer limits)
If a central DHCPv6 server is used, configure the local interface to forward requests:
```ios
interface GigabitEthernet0/0.10
 ipv6 dhcp relay destination 2001:db8:3:50::10
```

---

## 2. Access Control Lists (ACLs)

### Limit SSH Access (VTY Lines)
SSH management access to all routers and switches is only allowed from the Hamburg network (`2001:db8:1::/48`).

```ios
! Create ACL (apply on all devices)
ipv6 access-list RESTRICT-SSH
 remark Allow SSH only from Hamburg
 permit tcp 2001:db8:1::/48 any eq 22
 remark Block all other SSH traffic
 deny tcp any any eq 22
 ! Mandatory: Allow all other IPv6 traffic
 permit ipv6 any any

! Apply ACL to VTY lines
line vty 0 4
 ipv6 access-class RESTRICT-SSH in
 exit
```

### Limit Web Server Access (HTTP/HTTPS)
Rules for the Berlin Web Server (`2001:db8:3:50::10`):
* Hamburg clients are allowed to use HTTP (Port 80) and HTTPS (Port 443).
* Lübeck clients are only allowed to use HTTPS (Port 443). HTTP (Port 80) is blocked for Lübeck.

```ios
! Configure on the Berlin Router (RT-B-01)
ipv6 access-list WEB-ACCESS
 remark Hamburg allowed HTTP and HTTPS
 permit tcp 2001:db8:1::/48 host 2001:db8:3:50::10 eq 80
 permit tcp 2001:db8:1::/48 host 2001:db8:3:50::10 eq 443
 remark Lübeck allowed only HTTPS
 deny tcp 2001:db8:2::/48 host 2001:db8:3:50::10 eq 80
 permit tcp 2001:db8:2::/48 host 2001:db8:3:50::10 eq 443
 ! Allow all other traffic
 permit ipv6 any any

! Apply inbound on the Web Server subinterface
interface GigabitEthernet0/0.50
 ipv6 traffic-filter WEB-ACCESS in
```

### ICMPv6 Filtering (Ping Control)
*Important: Do not block NDP (Neighbor Discovery Protocol) packets, as this will break LAN communication completely.*

```ios
ipv6 access-list ICMP-CONTROL
 remark Allow NDP packets (mandatory)
 permit icmp any any nd-na
 permit icmp any any nd-ns
 remark Allow Echo Requests (Ping) only from Hamburg
 permit icmp 2001:db8:1::/48 any echo
 permit icmp any any echo-reply
 deny icmp any any
 permit ipv6 any any
```
