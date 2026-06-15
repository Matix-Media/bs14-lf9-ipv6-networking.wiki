# Design Decisions & Glossary

Explanations of chosen network components and terminology definitions.

---

## 1. Hardware Selection

* **Cisco ISR 4331 Routers:**  
  Standard routers selected for all branch sites. They natively support IPv6 functions (routing, NDP, ACLs) in hardware using ASICs, which prevents performance loss. They also offer the necessary modular slots for serial WAN interfaces.
* **Cisco Catalyst 3650 Switches:**  
  These Multilayer switches (Layer 3) allow us to configure VLANs and 802.1Q trunks, while also supporting Switched Virtual Interfaces (SVIs) with IPv6 addresses. This is necessary for secure remote management (SSH) from other networks.
* **Serial WAN Links:**  
  In Packet Tracer, serial cables are used to simulate direct point-to-point leased WAN lines without requiring tunnel protocol overhead. This keeps the configuration clean and forces explicit routing.

---

## 2. Protocols and Mechanisms

* **OSPFv3 vs. Static Routing:**  
  With 4 sites in a full-mesh topology, static routing would require too many manual entries and would not provide backup paths. OSPFv3 dynamically calculates paths. If a serial line goes down, OSPFv3 automatically forwards traffic through a neighboring site.
* **SLAAC with Stateless DHCPv6:**  
  SLAAC reduces the load on servers because clients generate their own IP addresses. However, because standard SLAAC does not distribute DNS server addresses, we use Stateless DHCPv6: the client gets its IP via SLAAC, but retrieves the DNS server IP from the DHCPv6 server.
* **Stateful DHCPv6 in Hamburg:**  
  In Hamburg, Stateful DHCPv6 is used for admin control. The DHCPv6 server assigns specific IP addresses to clients, allowing administrators to match client IPs to hardware MAC addresses in log files (auditing).
* **IPv6 ACLs:**  
  IPv6 does not use NAT (Network Address Translation). Every client has a globally unique public IP (GUA). Therefore, interface ACLs are necessary to block unauthorized access at the network boundary.

---

## 3. Glossary

* **Prefix Length:**  
  Indicates how many bits of the 128-bit IPv6 address represent the network (e.g., `/64` means the first 64 bits are the network ID, and the last 64 bits are the host interface ID).
* **GUA (Global Unicast Address):**  
  A public IPv6 address (starting with `2000::/3`) that is routable on the global internet.
* **ULA (Unique Local Address):**  
  A private IPv6 address (starting with `fd00::/8`) similar to private IPv4 addresses (RFC 1918). It is routed internally but blocked on the internet.
* **LLA (Link-Local Address):**  
  An address starting with `fe80::` that is only valid on the local network segment. Used for neighbor discovery and next-hop routing.
* **NDP (Neighbor Discovery Protocol):**  
  Replaces ARP in IPv6. Uses ICMPv6 to resolve MAC addresses, find local routers, and check for duplicate IP addresses (DAD).
* **Trunk / 802.1Q:**  
  A connection between a switch and a router that carries traffic for multiple VLANs by adding a tag (802.1Q) to identify each packet's VLAN.
* **Router-on-a-Stick:**  
  A routing design where a single physical router interface is divided into multiple virtual subinterfaces to route traffic between VLANs.
