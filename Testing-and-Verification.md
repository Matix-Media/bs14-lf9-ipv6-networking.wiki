# Testing & Verification

A test matrix to verify the network setup and a cheat sheet of useful troubleshooting commands.

---

## 1. Test Matrix

*Note: Run these tests directly in the CLI of client PCs or routers. Avoid using the Packet Tracer graphic "envelope" tool.*

| Test ID | From | To / Service | Protocol / Port | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **T01** | `RT-HH-01` | `fd00::1:2` (RT-HL-01 WAN) | ICMP (Ping) | Ping successful (WAN link is up) | [ ] |
| **T02** | `RT-HH-01` | `2001:db8:3:50::10` (Web Server Berlin) | ICMP (Ping) | Ping successful (OSPFv3 routing works) | [ ] |
| **T03** | `CLI-HH-V10` | `2001:db8:1:10::1` (Default Gateway) | ICMP (Ping) | Ping successful (Gateway reaches client) | [ ] |
| **T04** | `CLI-HH-V10` | `2001:db8:1:20::10` (VLAN 20 Client) | ICMP (Ping) | Ping successful (Inter-VLAN routing works) | [ ] |
| **T05** | `CLI-HH-V10` | `2001:db8:3:50::10` (Web Server Berlin) | ICMP (Ping) | Ping successful (End-to-end routing works) | [ ] |
| **T06** | `CLI-HH-V10` | `RT-B-01` | SSH (Port 22) | Login prompt appears (SSH access allowed) | [ ] |
| **T07** | `CLI-HL-V30` | `RT-B-01` | SSH (Port 22) | Connection refused/timeout (VTY ACL blocks HL) | [ ] |
| **T08** | `CLI-HH-V10` | `[2001:db8:3:50::10]` (Web Server Berlin) | HTTP (Port 80) | Web page loads | [ ] |
| **T09** | `CLI-HL-V30` | `[2001:db8:3:50::10]` (Web Server Berlin) | HTTP (Port 80) | Connection refused (ACL blocks Port 80 for HL) | [ ] |
| **T10** | `CLI-HL-V30` | `[2001:db8:3:50::10]` (Web Server Berlin) | HTTPS (Port 443) | Web page loads securely | [ ] |
| **T11** | `RT-HH-01` | Neighbors | OSPFv3 | 3 active OSPFv3 neighbors | [ ] |
| **T12** | `CLI-HH-V10` | Interface IP | DHCPv6 / SLAAC | Client has an IP and the correct DNS server | [ ] |

---

## 2. Useful Troubleshooting Commands (Cheat Sheet)

### Interface & IP Status
* **Check all interfaces and their IPv6 addresses:**
  ```ios
  show ipv6 interface brief
  ```
* **View detailed interface settings (including RA flags):**
  ```ios
  show ipv6 interface GigabitEthernet0/0.10
  ```

### Routing Verification
* **Show the complete IPv6 routing table:**
  ```ios
  show ipv6 route
  ```
* **Show static routes only:**
  ```ios
  show ipv6 route static
  ```
* **Show OSPFv3-learned routes only:**
  ```ios
  show ipv6 route ospf
  ```

### OSPFv3 Operations
* **List active OSPFv3 neighbors:**
  ```ios
  show ipv6 ospf neighbor
  ```
* **View the OSPFv3 database:**
  ```ios
  show ipv6 ospf database
  ```

### DHCPv6 Services
* **View configured DHCPv6 pools:**
  ```ios
  show ipv6 dhcp pool
  ```
* **View active IP leases:**
  ```ios
  show ipv6 dhcp binding
  ```

### ACL Matches
* **View ACL configurations and hit counts:**
  ```ios
  show ipv6 access-list
  ```
