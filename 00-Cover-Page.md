# Streamline GmbH: Native IPv6 Migration
## Comprehensive Network Documentation & Transition Plan

---

### Project Metadata
* **Subject:** Lernfeld 9 (Network Design and Migration)
* **Client:** Streamline GmbH
* **Contractor:** Baltic Networks (Group Project)
* **Version:** 1.0 (Final Release)
* **Date:** June 15, 2026
* **Language:** English (Submitted for Grading)

---

### Group Members & Roles
* **Lukas Jadlowski** – Lead Network Architect (Core Router & WAN Link Configuration)
* **Loek de Graaf** – Systems Engineer & IPAM Coordinator (VLANs, Address Tables, & Switch Config)
* **Max Heilmann** – Security Specialist (Access Control Lists & Remote SSH Hardening)
* **Ben Wambold** – QA & Verification Engineer (Verification Matrix, DHCPv6 Services, & Troubleshooting)

---

### Executive Summary
This document presents the complete design, implementation, and validation of a native IPv6-only network architecture for Streamline GmbH. The company's four primary locations (Hamburg Headquarters, Lübeck Branch, Berlin Server Center, and Munich Branch) are interconnected via a high-availability full-mesh WAN topology using serial lines.

By bypassing Dual-Stack (which increases the attack surface and routing overhead) and migrating directly to a native IPv6-only infrastructure, Streamline GmbH establishes a robust, highly scalable network. Key characteristics of the implemented solution include:
1. **Subnetting Design:** A hierarchical Global Unicast Address (GUA) prefix assignment per site, allowing efficient route summarization.
2. **Dynamic Routing:** OSPFv3 configured across Area 0 with passive interfaces on user subnets for routing efficiency and protection.
3. **Host Address Configuration:** Stateless DHCPv6 (SLAAC combined with DNS configuration delivery) implemented across branches, and Stateful DHCPv6 activated for Hamburg VLAN 10 to support administrative auditing requirements.
4. **Security & Access Control:** Restrictive IPv6 Access Control Lists (ACLs) applied to VTY lines to restrict SSH management access to the Hamburg headquarters, and HTTP/HTTPS access filters deployed on web server interfaces.

This documentation serves as a step-by-step implementation guide, verification record, and architectural design log for the migration project.
