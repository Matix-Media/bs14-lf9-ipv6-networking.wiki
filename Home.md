# Streamline IPv6 Network Migration (v3)

Documentation for the network connection and IPv6 migration of Streamline GmbH for Baltic Networks (School Project LF9/10).

---

## Navigation

### Core Deliverables (Required for Final Grade)
* [0. Cover Page](00-Cover-Page) - Title page, executive summary, and project metadata
* [1. Conventions](01-Conventions) - Naming rules, IPAM guidelines, and passwords
* [2. Network Documentation & IPAM](02-Documentation-and-IPAM) - Complete IP address tables, port assignment plan, and topology diagram
* [3. Testing & Verification](03-Testing-and-Verification) - Verification matrix and CLI validation commands
* [4. Group Reflection](04-Group-Reflection) - Group teamwork evaluation, competencies, challenges, and takeaways

### Reference & Study Materials (Optional / Not Required for Grade)
* [10. Fundamentals](10-Fundamentals) - IPv6 address types, autoconfiguration, and OSPFv3 theory
* [11. Basic Configuration Setup](11-Setup-Basic-Configuration) - CLI configuration steps for hostname, banners, and SSH
* [12. WAN Links Setup](12-Setup-WAN-Links) - CLI configuration for full-mesh serial links
* [13. VLANs & Routing Setup](13-Setup-VLANs-and-Routing) - CLI setup for switchports, trunks, static routing, and OSPFv3
* [14. Clients & Servers Setup](14-Setup-Clients-and-Servers) - IP settings configuration for endpoints and servers
* [15. DHCPv6 & ACLs Setup](15-Setup-DHCPv6-and-ACLs) - CLI configuration for SLAAC, DHCPv6 pools, and Access Control Lists
* [16. Troubleshooting Guide](16-Troubleshooting) - Common Packet Tracer issues and how to resolve them
* [17. Design Decisions & Glossary](17-Design-Decisions-and-Glossary) - Rationale for choices and simple explanations of technical terms
* [18. Developer's Guide](18-Developer-Guide) - Explanation of the network and migration using software development analogies

---

## Scenario & Topology

Streamline GmbH (Streaming marketing, 120 employees, HQ Hamburg) is migrating its entire network from IPv4 to native IPv6 (no Dual-Stack). The network consists of 4 sites connected in a full-mesh topology using serial WAN lines.

| Site | Router | Switch (Catalyst 3650) | VLANs | Connected Devices |
| :--- | :--- | :--- | :--- | :--- |
| Hamburg (HH) | RT-HH-01 | SW-HH-01 | V10, V20 | 2 Client PCs |
| Lübeck (HL) | RT-HL-01 | SW-HL-01 | V30, V40 | 2 Client PCs |
| Berlin (B) | RT-B-01 | SW-B-01 | V50 | DNS + Web Server |
| Munich (M) | RT-M-01 | SW-M-01 | V60 | Web Server |

*The 4 routers are connected in a full-mesh via serial WAN links (6 point-to-point connections in total).*

---

## MoSCoW Priorities

* **Must:**
  * IPv6 address planning & IPAM
  * Basic configuration of all devices (Hostname, banner, passwords, SSH)
  * VLANs V10–V60 + Switch-Ports
  * Static IPv6 configuration for clients & servers
  * Static routing (pre-OSPF baseline)
  * OSPFv3 dynamic routing (Area 0, PID 42)
  * DHCPv6 SLAAC + Server (all sites)
  * ACL: SSH only from Hamburg, HTTP/HTTPS rules for Web Servers
* **Should:**
  * DHCPv6 Stateful (Hamburg VLAN 10)
  * Additional ACL rule (ICMPv6 control)
  * Complete IPAM and configuration documentation
* **Could:**
  * Central DHCPv6 service (documentation only)
  * Hosting this documentation as a website on the Berlin Server
* **Won't:**
  * Dual-Stack
  * NAT / NAT64
  * IPv4 anywhere

---

## Order of Work

1. **Address Planning:** Design the IPAM table.
2. **Topology Setup:** Connect all hardware in Packet Tracer.
3. **Basic Config:** Configure hostname, banner, passwords, and SSH on ALL devices.
4. **WAN Links:** Configure serial interfaces on all routers.
5. **Router-Subinterfaces:** Set up Router-on-a-Stick (Gi0/0/0.X) for VLANs.
6. **Switchports:** Create VLANs, assign Access ports, and configure trunk ports to the router.
7. **End Devices:** Configure static IPs for clients and servers.
8. **Static Routing:** Configure baseline static routes and verify with ping.
9. **OSPFv3 Routing:** Set up OSPFv3, verify neighbor adjacency, and remove static routes.
10. **DHCPv6 Server:** Set up SLAAC+DHCPv6 and Stateful DHCPv6 pools.
11. **Access Control Lists:** Configure ACLs for SSH restrictions and Web server access.
12. **Final Verification:** Perform tests and finalize the documentation.
