# Streamline IPv6 Network Migration

Documentation for the network connection and IPv6 migration of Streamline GmbH for Baltic Networks (School Project LF9).

---

## Navigation
* [1. Fundamentals](Fundamentals) - IPv6 address types, autoconfiguration, and OSPFv3 theory
* [2. Conventions](Conventions) - Naming rules, IPAM guidelines, and passwords
* [3. Basic Configuration](Setup-Basic-Configuration) - Initial setup for routers and switches
* [4. VLANs & Routing](Setup-VLANs-and-Routing) - VLAN setup, Inter-VLAN routing, and OSPFv3
* [5. DHCPv6 & ACLs](Setup-DHCPv6-and-ACLs) - IP address assignment and traffic-filtering ACLs
* [6. IPAM & Documentation](Documentation-and-IPAM) - Complete IP address tables for all sites and WAN links
* [7. Testing & Verification](Testing-and-Verification) - Verification matrix and CLI troubleshooting commands
* [8. Design Decisions & Glossary](Design-Decisions-and-Glossary) - Rationale for choices and simple explanations of technical terms
* [9. Developer's Guide](Developer-Guide) - Explanation of the network and migration using software development analogies

---

## Scenario & Topology

Streamline GmbH is migrating its entire network from IPv4 to native IPv6 (no Dual-Stack). The network consists of 4 sites (Hamburg, Lübeck, Berlin, Munich) connected in a full-mesh topology using serial WAN lines.

| Site | Router | Switch | VLANs | Connected Devices |
| :--- | :--- | :--- | :--- | :--- |
| Hamburg (HH) | RT-HH-01 | SW-HH-01 | V10, V20 | 2 Client PCs |
| Lübeck (HL) | RT-HL-01 | SW-HL-01 | V30, V40 | 2 Client PCs |
| Berlin (B) | RT-B-01 | SW-B-01 | V50 | DNS + Web Server |
| Munich (M) | RT-M-01 | SW-M-01 | V60 | Web Server |

*The 4 routers are connected in a full-mesh via serial WAN links (6 point-to-point connections in total).*

---

## MoSCoW Priorities

* **Must:** IPAM, basic device setup, VLANs, static routing, OSPFv3 (PID 42, Area 0), Stateless DHCPv6, SSH- and HTTP/HTTPS-ACLs, basic device securing (passwords, banner, SSH).
* **Should:** Stateful DHCPv6 (Hamburg V10), complete IPAM and configuration documentation.
* **Could:** DHCPv6 Relay (documented due to Packet Tracer limitations), hosting this wiki on the local Berlin Web Server.
* **Won't:** Dual-Stack, NAT/NAT64, IPv4.
