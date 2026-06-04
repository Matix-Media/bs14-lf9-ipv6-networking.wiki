# Documentation & IPAM

An overview of all subnets, transport networks, and IP allocations.

---

## 1. Subnet Plan (Global Unicast - GUA)

The base prefix is `2001:db8::/32`. Subnets are divided per site into `/48` blocks, and then into `/64` subnets for each VLAN:

| Site | VLAN | Network ID (GUA /64) | Gateway IP (`::1`) | Management Switch (`::2`) | Description |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **Hamburg (HH)** | `10` | `2001:db8:1:10::/64` | `2001:db8:1:10::1` | `2001:db8:1:10::2` | HH-Users-A & Management |
| | `20` | `2001:db8:1:20::/64` | `2001:db8:1:20::1` | – | HH-Users-B |
| **Lübeck (HL)** | `30` | `2001:db8:2:30::/64` | `2001:db8:2:30::1` | `2001:db8:2:30::2` | HL-Users-A & Management |
| | `40` | `2001:db8:2:40::/64` | `2001:db8:2:40::1` | – | HL-Users-B |
| **Berlin (B)** | `50` | `2001:db8:3:50::/64` | `2001:db8:3:50::1` | `2001:db8:3:50::2` | Server subnet (Web + DNS) |
| **Munich (M)** | `60` | `2001:db8:4:60::/64` | `2001:db8:4:60::1` | `2001:db8:4:60::2` | Server subnet (Web) |

---

## 2. WAN Transport Networks (Unique Local - ULA)

WAN point-to-point connections use the ULA prefix `fd00::/8`, with a `/64` subnet for each link:

| WAN Link | Network ID (ULA /64) | Router A IP (Interface) | Router B IP (Interface) |
| :--- | :--- | :--- | :--- |
| **HH ↔ HL** | `fd00:0:0:1::/64` | `fd00::1:1` (`Se0/1/0` HH) | `fd00::1:2` (`Se0/1/0` HL) |
| **HH ↔ B** | `fd00:0:0:2::/64` | `fd00::2:1` (`Se0/1/1` HH) | `fd00::2:2` (`Se0/1/0` B) |
| **HH ↔ M** | `fd00:0:0:3::/64` | `fd00::3:1` (`Se0/2/0` HH) | `fd00::3:2` (`Se0/1/0` M) |
| **HL ↔ B** | `fd00:0:0:4::/64` | `fd00::4:1` (`Se0/1/1` HL) | `fd00::4:2` (`Se0/1/1` B) |
| **HL ↔ M** | `fd00:0:0:5::/64` | `fd00::5:1` (`Se0/2/0` HL) | `fd00::5:2` (`Se0/1/1` M) |
| **B ↔ M** | `fd00:0:0:6::/64` | `fd00::6:1` (`Se0/2/0` B) | `fd00::6:2` (`Se0/2/0` M) |

---

## 3. Server IPs

The servers have static IP assignments:
* **DNS + Web Server (Berlin):** `2001:db8:3:50::10/64`
* **Web Server (Munich):** `2001:db8:4:60::10/64`

---

## 4. Excel IPAM Template

We recommend organizing your IPAM spreadsheet in Excel using the following tabs:

* **Tab 1: LAN Subnets:**  
  Columns: Site, Device, Interface, VLAN-ID, IPv6-GUA-Address, Prefix, Type, Gateway IP, Description.
* **Tab 2: WAN Links:**  
  Columns: Link Name, ULA Network ID, Router A, Interface A, IP A, Router B, Interface B, IP B.
* **Tab 3: VLANs:**  
  Columns: VLAN-ID, Name, Site, Network ID, Gateway, DHCP Mode.
* **Tab 4: Passwords:**  
  Columns: Device, Hostname, Type, Console Password, Enable Secret, SSH Username, SSH Password.
* **Tab 5: Change-Log:**  
  Columns: Date, Device, Change description, User, Test status.
