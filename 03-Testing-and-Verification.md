# Testing & Verification

A test matrix to verify the network setup and a cheat sheet of useful validation commands.

---

## 1. Test Matrix

> [!IMPORTANT]
> Always run these tests directly in the CLI of the client PCs or routers. Avoid using the Packet Tracer graphic "envelope" tool as it is unreliable for complex network protocols.

| Test ID | From | Target Destination | Protocol / Port | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **T01** | `RT-HH-01` | `fd00:0:0:1::2` (RT-HL-01) | ICMP (Ping) | Ping successful (WAN HH ↔ HL is up) | [ ] |
| **T02** | `RT-HH-01` | `fd00:0:0:2::2` (RT-B-01) | ICMP (Ping) | Ping successful (WAN WAN HH ↔ B is up) | [ ] |
| **T03** | `RT-HH-01` | `fd00:0:0:3::2` (RT-M-01) | ICMP (Ping) | Ping successful (WAN HH ↔ M is up) | [ ] |
| **T04** | `RT-HL-01` | `fd00:0:0:4::2` (RT-B-01) | ICMP (Ping) | Ping successful (WAN HL ↔ B is up) | [ ] |
| **T05** | `RT-HL-01` | `fd00:0:0:5::2` (RT-M-01) | ICMP (Ping) | Ping successful (WAN HL ↔ M is up) | [ ] |
| **T06** | `RT-B-01` | `fd00:0:0:6::2` (RT-M-01) | ICMP (Ping) | Ping successful (WAN B ↔ M is up) | [ ] |
| **T07** | Client HH | `2001:db8:3:50::10` (Berlin Server) | ICMP (Ping) | Ping successful (End-to-end routing) | [ ] |
| **T08** | Client HH | `2001:db8:4:60::10` (Munich Server) | ICMP (Ping) | Ping successful (End-to-end routing) | [ ] |
| **T09** | Client HL | `2001:db8:3:50::10` (Berlin Server) | ICMP (Ping) | Ping successful (End-to-end routing) | [ ] |
| **T10** | Berlin Server | `2001:db8:4:60::10` (Munich Server) | ICMP (Ping) | Ping successful (Inter-site server sync) | [ ] |
| **T11** | Client HH | Any Router / Switch Management SVI | SSH (Port 22) | Login prompt appears (SSH allowed) | [ ] |
| **T12** | Client HL | Any Router / Switch Management SVI | SSH (Port 22) | Connection timeout (Blocked by VTY ACL) | [ ] |
| **T13** | Client HH | `2001:db8:3:50::10` | HTTP (Port 80) | Web page loads successfully (200 OK) | [ ] |
| **T14** | Client HL | `2001:db8:3:50::10` | HTTP (Port 80) | Connection refused (Blocked by Web ACL) | [ ] |
| **T15** | Client HL | `2001:db8:3:50::10` | HTTPS (Port 443) | Web page loads securely (200 OK) | [ ] |
| **T16** | Any Router | Neighbor Routers | OSPFv3 | 3 active OSPFv3 neighbors | [ ] |
| **T17** | Any Router | DHCPv6 Service | DHCPv6 | DHCPv6 pool is visible and active | [ ] |

---

## 2. Useful Verification Commands (Cheat Sheet)

### Interface & IP Status
* **Check all interfaces and their IPv6 addresses:**
  ```ios
  show ipv6 interface brief
  ```
* **View detailed interface settings (including RA flags):**
  ```ios
  show ipv6 interface GigabitEthernet0/0/0.10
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
* **View ACL configurations and match counters:**
  ```ios
  show ipv6 access-list
  ```

### Switch Verification
* **View VLAN assignments:**
  ```ios
  show vlan brief
  ```
* **Verify trunk status:**
  ```ios
  show interfaces trunk
  ```
