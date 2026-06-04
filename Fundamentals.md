# Fundamentals

A summary of the main network concepts needed for the IPv6 migration and configuration.

---

## 1. IPv6 Address Types

Unlike IPv4, IPv6 addresses are 128 bits long and written in hexadecimal notation. We use three address types in this project:

### Global Unicast Address (GUA)
* **Range:** `2000::/3` (simulated using `2001:db8::/32`)
* **Use:** Similar to public IPv4 addresses. They are globally unique and routable on the internet.
* **Structure:** Consists of a global routing prefix, a subnet ID, and a 64-bit interface ID (host part).

### Unique Local Address (ULA)
* **Range:** `fc00::/7` (commonly `fd00::/8`)
* **Use:** Similar to private IPv4 addresses (RFC 1918). They are only routed internally within the company and not on the public internet.
* **Einsatz:** Used for WAN connections (serial point-to-point links between routers).

### Link-Local Address (LLA)
* **Range:** `fe80::/10`
* **Use:** Automatically generated on every IPv6 interface. They are only valid inside the local Layer 2 network segment (link).
* **Einsatz:** Essential for Neighbor Discovery Protocol (NDP) and used as the Next-Hop address for routing protocols like OSPFv3.

---

## 2. IP Assignment (SLAAC vs. DHCPv6)

IP addresses are distributed to clients using Router Advertisements (RA) sent by the router:

* **SLAAC (Stateless Address Autoconfiguration):**
  * The client receives the network prefix from the router's RA and creates its own host ID (using EUI-64 or a random number).
  * No DHCPv6 server is required.

* **Stateless DHCPv6 (SLAAC + DHCPv6):**
  * The client gets its IP address and default gateway using SLAAC.
  * The client asks a DHCPv6 server for additional settings like DNS server addresses.
  * **Flags in RA:** `other-config-flag` (O-Flag) = 1, `managed-config-flag` (M-Flag) = 0.

* **Stateful DHCPv6:**
  * The client gets both its IP address and DNS settings from the DHCPv6 server (similar to traditional DHCP in IPv4).
  * **Flags in RA:** `managed-config-flag` (M-Flag) = 1.

---

## 3. OSPFv3

OSPFv3 is the IPv6 version of the Open Shortest Path First routing protocol. Key differences from OSPFv2 (IPv4):
* **Routing per Link:** OSPFv3 runs on the local link, not on the IP subnet.
* **Next Hop:** Link-Local addresses (`fe80::`) are used as next-hop destinations for all routing updates.
* **Router-ID:** Since there are no IPv4 addresses configured, you must set a 32-bit Router ID (in IPv4 format, e.g., `1.1.1.1`) manually. OSPFv3 will not start without it.

---

## 4. Access Control Lists (ACLs)

IPv6 ACLs filter traffic based on source/destination IPs and ports. Important details:
* **Implicit NDP Permits:** At the end of every IPv6 ACL, Neighbor Discovery Protocol (NDP) packets (`permit icmp any any nd-na` and `permit icmp any any nd-ns`) are allowed automatically. This prevents the ACL from blocking local MAC-address resolution.
* **Explicit Permit Required:** After the implicit NDP rules, there is an implicit `deny ipv6 any any`. If you want to allow general traffic, you must end the ACL with `permit ipv6 any any`.
* **Application:** Applied to interfaces using the command `ipv6 traffic-filter [Name] [in|out]`.
