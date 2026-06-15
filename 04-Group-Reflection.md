# Group Reflection & Competency Review

This section details our group's reflection on the teamwork, project execution, and the technical competencies acquired during the Streamline GmbH IPv6 migration project.

---

## 1. Teamwork and Division of Labor

Our group structured the project by dividing responsibilities based on individual strengths and learning goals, while ensuring that every member maintained a comprehensive overview of the entire network topology and implementation.

* **Task Distribution:**
  * **Network Topology & Address Space Design (IPAM):** Formulated as a collaborative group exercise to ensure a solid foundation.
  * **Basic & Core WAN Configurations:** Handled by the Lead Network Architect and Systems Engineer.
  * **Dynamic OSPFv3 Routing & Services (DHCPv6):** Implemented and validated by the Systems Engineer and QA Engineer.
  * **Security Policies & Access Control Lists:** Structured and deployed by the Security Specialist.
  * **Verification Matrix & Documentation:** Compiled jointly by the QA Engineer and Security Specialist.

* **Communication & Collaboration:**
  * We utilized a shared git repository (`wiki_local` and the code repository) to maintain version control of configurations and documentation.
  * Short daily syncs (10-minute standups) were conducted to identify blockers (e.g., interface naming mismatches or routing table convergence issues) and align on next steps.
  * During the troubleshooting phase, we pair-programmed in Packet Tracer to trace packets and resolve ACL issues together.

---

## 2. What Went Well and Why

### Hierarchical IPAM Framework
* **Outcome:** The initial address allocation schema (`2001:db8::/32` GUA divided into `/48` site blocks and `/64` VLAN subnets) was designed perfectly from the start.
* **Why:** Spending sufficient time planning on paper before writing configurations prevented subnet overlapping and address confusion. This made the OSPFv3 configurations much easier to implement because the prefixes followed a clear logical hierarchy.

### Rapid OSPFv3 Convergence
* **Outcome:** The dynamic routing protocol formed adjacencies and converged without routing loops.
* **Why:** Using Router-IDs formatted as standard 32-bit identifiers (`1.1.1.1` to `4.4.4.4`) and applying OSPFv3 directly on the interfaces (`ipv6 ospf 42 area 0`) worked seamlessly. Standardizing the interface configurations across all routers minimized syntax errors.

---

## 3. Challenges and What Went Badly

### Neighbor Discovery Protocol (NDP) and ACL Conflicts
* **Problem:** In our initial security configuration, we blocked all ICMPv6 traffic on the WAN links to secure the network. This immediately broke all communication, and the routers could no longer reach each other, even though the routes were correctly configured in the routing tables.
* **Why:** In IPv6, the Neighbor Discovery Protocol (NDP) uses ICMPv6 types 135 (Neighbor Solicitation) and 136 (Neighbor Advertisement) to resolve Layer 2 MAC addresses. By blocking all ICMPv6 traffic, we prevented the routers from resolving neighbor link-local addresses.
* **Resolution:** We refactored the ACL (`ICMP-CONTROL`) to explicitly permit `nd-ns` and `nd-na` packets before any `deny` statements.

### Serial Link Naming Discrepancies
* **Problem:** During the initial phase, some WAN interfaces were configured on incorrect serial ports (e.g., configuring `Serial0/1/1` instead of `Serial0/1/0` in Packet Tracer).
* **Why:** Cable placements in Packet Tracer can be hard to read visually.
* **Resolution:** We established a clear Port Assignment Plan and double-checked connections using the `show ip interface brief` command on all routers to map the physical cables to logical interfaces.

---

## 4. Acquired Competencies and Identified Deficits

### Acquired Competencies:
* **Native IPv6 Networking:** Developed a deep understanding of IPv6 addresses (GUAs, ULAs, LLAs) and how they differ from IPv4 (lack of NAT, reliance on NDP instead of ARP).
* **Dynamic Routing with OSPFv3:** Learned how to configure and verify OSPFv3 on Cisco devices, manage passive interfaces, and interpret the IPv6 routing table.
* **Granular Security Filtering:** Gained practical experience in writing and applying IPv6 access lists, including VTY line control and port-specific traffic filtering.
* **Autoconfiguration Protocols:** Successfully implemented both Stateless DHCPv6 (SLAAC + DHCPv6 options) and Stateful DHCPv6, understanding when to use each configuration.

### Remaining Deficits / Further Study:
* **Centralized DHCPv6 Architectures:** While we documented the concept of a central DHCPv6 server using helper addresses (`ipv6 dhcp relay`), we did not implement it in this Packet Tracer lab due to simulator limitations. Understanding complex enterprise DHCPv6 relaying remains a growth area.
* **IPv6 Security Vector Analysis:** We noticed that without NAT, securing host firewalls is critical. We would like to study more about IPv6-specific security threats, such as rogue RA (Router Advertisement) protection mechanisms (RA Guard).

---

## 5. Key Takeaways for Future Projects

1. **Invest in Address Planning:** Proper IPAM design is the single most critical factor in successful IPv6 migrations. 
2. **Understand Protocol Dependencies:** You cannot treat IPv6 like "IPv4 with longer addresses." Protocols like NDP and ICMPv6 are foundational to the operational state of the network and must not be blocked blindly by firewall policies.
3. **Automate and Version Control:** Maintaining the device configuration templates in git allowed us to recover quickly from misconfigurations. In future projects, we would like to explore network automation tools (like Ansible or Netmiko) to deploy configurations instead of copy-pasting via CLI.
