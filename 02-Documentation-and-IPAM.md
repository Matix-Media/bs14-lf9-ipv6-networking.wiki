# Network Documentation, IPAM & Port Assignment Plan

This section provides the complete network documentation for Streamline GmbH. It contains the visual network topology, the IP Address Management (IPAM) tables, the Port Assignment Plan, and the routing tables.

---

## 1. Network Topology

The network for Streamline GmbH is designed as a multi-site branch network. The four main sites (Hamburg, Lübeck, Berlin, and Munich) are interconnected via serial WAN lines in a redundant **full-mesh topology**. This design ensures that if any single serial connection fails, OSPFv3 can route traffic dynamically through an alternative path.

The diagram below shows the physical interfaces, subnets, and device associations for all sites.

```mermaid
graph TB

    %% ── WAN Core (full-mesh between routers) ──────────────────────────────
    RT-HH["🖥 RT-HH-01 · Hamburg"]
    RT-HL["🖥 RT-HL-01 · Lübeck"]
    RT-B["🖥 RT-B-01 · Berlin"]
    RT-M["🖥 RT-M-01 · Munich"]

    RT-HH ===|"fd00:0:0:1::/64"| RT-HL
    RT-HH ===|"fd00:0:0:2::/64"| RT-B
    RT-HH ===|"fd00:0:0:3::/64"| RT-M
    RT-HL ===|"fd00:0:0:4::/64"| RT-B
    RT-HL ===|"fd00:0:0:5::/64"| RT-M
    RT-B  ===|"fd00:0:0:6::/64"| RT-M

    %% ── Hamburg LAN ────────────────────────────────────────────────────────
    subgraph HH ["🏢 Hamburg HQ"]
        direction TB
        SW-HH(["SW-HH-01"])
        CLI-HH1["💻 PC-HH-1\nVLAN 10 · 2001:db8:1:10::/64"]
        CLI-HH2["💻 PC-HH-2\nVLAN 20 · 2001:db8:1:20::/64"]
        SW-HH --- CLI-HH1
        SW-HH --- CLI-HH2
    end
    RT-HH --- SW-HH

    %% ── Lübeck LAN ─────────────────────────────────────────────────────────
    subgraph HL ["🏢 Lübeck Branch"]
        direction TB
        SW-HL(["SW-HL-01"])
        CLI-HL1["💻 PC-HL-1\nVLAN 30 · 2001:db8:2:30::/64"]
        CLI-HL2["💻 PC-HL-2\nVLAN 40 · 2001:db8:2:40::/64"]
        SW-HL --- CLI-HL1
        SW-HL --- CLI-HL2
    end
    RT-HL --- SW-HL

    %% ── Berlin LAN ─────────────────────────────────────────────────────────
    subgraph B ["🏢 Berlin Server Center"]
        direction TB
        SW-B(["SW-B-01"])
        SRV-DNS[("DNS + Web Server\nVLAN 50 · 2001:db8:3:50::/64")]
        SW-B --- SRV-DNS
    end
    RT-B --- SW-B

    %% ── Munich LAN ─────────────────────────────────────────────────────────
    subgraph M ["🏢 Munich Branch"]
        direction TB
        SW-M(["SW-M-01"])
        SRV-WEB[("Web Server\nVLAN 60 · 2001:db8:4:60::/64")]
        SW-M --- SRV-WEB
    end
    RT-M --- SW-M
```

### Topology Description and Component Layout

The network topology plan for Streamline GmbH is organized into four distinct locations interconnected via a redundant WAN core:

* **Hamburg Headquarters (HH):** The gateway is `RT-HH-01` connected to switch `SW-HH-01` via a trunk line carrying VLAN 10 (`2001:db8:1:10::/64` for Client-HH-1) and VLAN 20 (`2001:db8:1:20::/64` for Client-HH-2).
* **Lübeck Branch Office (HL):** The gateway is `RT-HL-01` trunked to switch `SW-HL-01` carrying VLAN 30 (`2001:db8:2:30::/64` for Client-HL-1) and VLAN 40 (`2001:db8:2:40::/64` for Client-HL-2).
* **Berlin Server Center (B):** The gateway is `RT-B-01` trunked to switch `SW-B-01` for VLAN 50 (`2001:db8:3:50::/64`), hosting the primary static DNS and Web Server (`2001:db8:3:50::10`).
* **Munich Branch Office (M):** The gateway is `RT-M-01` trunked to switch `SW-M-01` for VLAN 60 (`2001:db8:4:60::/64`), hosting a backup Web Server (`2001:db8:4:60::10`).

The WAN connections (represented by thick lines `===`) form a full-mesh WAN network using serial links. These point-to-point connections are configured with private Unique Local Addresses (ULA) ranging from `fd00:0:0:1::/64` to `fd00:0:0:6::/64`. This full-mesh design prevents a single point of failure: if a serial line is disconnected, OSPFv3 automatically reroutes packets through the remaining pathways.

---

## 2. IP Address Management (IPAM)

To ensure clean address allocation and facilitate route summarization, a structured hierarchy is applied. The global routing prefix assigned to Streamline GmbH is `2001:db8::/32`. Each site is allocated a `/48` block, which is then divided into `/64` subnets for individual VLANs.

### LAN Subnets (Global Unicast Addresses - GUA)

The table below shows the assigned GUAs for the user and server subnets. Default gateways always occupy the first address (`::1`), and the management interface of the switches occupies the second address (`::2`).

| Site | VLAN | Subnet GUA (/64) | Default Gateway (`::1`) | Switch Management SVI (`::2`) | Description |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **Hamburg (HH)** | `10` | `2001:db8:1:10::/64` | `2001:db8:1:10::1` | `2001:db8:1:10::2` | HH-Users-A & Management |
| | `20` | `2001:db8:1:20::/64` | `2001:db8:1:20::1` | – | HH-Users-B |
| **Lübeck (HL)** | `30` | `2001:db8:2:30::/64` | `2001:db8:2:30::1` | `2001:db8:2:30::2` | HL-Users-A & Management |
| | `40` | `2001:db8:2:40::/64` | `2001:db8:2:40::1` | – | HL-Users-B |
| **Berlin (B)** | `50` | `2001:db8:3:50::/64` | `2001:db8:3:50::1` | `2001:db8:3:50::2` | Server Subnet (DNS + Web) |
| **Munich (M)** | `60` | `2001:db8:4:60::/64` | `2001:db8:4:60::1` | `2001:db8:4:60::2` | Server Subnet (Web) |

### WAN Transport Networks (Unique Local Addresses - ULA)

For the point-to-point connections between routers, the private ULA block `fd00:0:0:X::/64` is utilized. In these networks, the router that comes first alphabetically receives the host address `::1`, while the second receives `::2`.

| WAN Link | Subnet ULA (/64) | Router A IP (Interface) | Router B IP (Interface) | Description |
| :--- | :--- | :--- | :--- | :--- |
| **HH ↔ HL** | `fd00:0:0:1::/64` | `fd00:0:0:1::1` (`Se0/1/0` HH) | `fd00:0:0:1::2` (`Se0/1/0` HL) | WAN Hamburg to Lübeck |
| **HH ↔ B** | `fd00:0:0:2::/64` | `fd00:0:0:2::1` (`Se0/1/1` HH) | `fd00:0:0:2::2` (`Se0/1/1` B) | WAN Hamburg to Berlin |
| **HH ↔ M** | `fd00:0:0:3::/64` | `fd00:0:0:3::1` (`Se0/2/0` HH) | `fd00:0:0:3::2` (`Se0/2/0` M) | WAN Hamburg to Munich |
| **HL ↔ B** | `fd00:0:0:4::/64` | `fd00:0:0:4::1` (`Se0/2/0` HL) | `fd00:0:0:4::2` (`Se0/2/0` B) | WAN Lübeck to Berlin |
| **HL ↔ M** | `fd00:0:0:5::/64` | `fd00:0:0:5::1` (`Se0/1/1` HL) | `fd00:0:0:5::2` (`Se0/1/0` M) | WAN Lübeck to Munich |
| **B ↔ M** | `fd00:0:0:6::/64` | `fd00:0:0:6::1` (`Se0/1/0` B) | `fd00:0:0:6::2` (`Se0/1/1` M) | WAN Berlin to Munich |

### Server Static Addresses

Servers require static addressing for high availability and naming services:
* **DNS + Web Server (Berlin):** `2001:db8:3:50::10/64` (Default Gateway: `::1`)
* **Web Server (Munich):** `2001:db8:4:60::10/64` (Default Gateway: `::1`)

---

## 3. Port Assignment Plan (Portbelegungsplan)

This port assignment plan details the physical cabling and switchport modes for all routers and switches in the project, facilitating hardware maintenance and physical verification.

### Routers (Cisco ISR 4331)

All routers use the primary interface `GigabitEthernet0/0/0` as a trunk connection to their local switch via 802.1Q subinterfaces (Router-on-a-Stick).

| Router | Interface | Connected Device | VLAN | IP Address | Mode / Status |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **RT-HH-01** | `Gi0/0/0` | SW-HH-01 (`Gi1/0/1`) | – | *Physical Trunk Link* | Trunk / Enabled |
| | `Gi0/0/0.10` | LAN (Vlan 10) | 10 | `2001:db8:1:10::1/64` | Subinterface dot1Q 10 |
| | `Gi0/0/0.20` | LAN (Vlan 20) | 20 | `2001:db8:1:20::1/64` | Subinterface dot1Q 20 |
| | `Se0/1/0` | RT-HL-01 (`Se0/1/0`) | WAN | `fd00:0:0:1::1/64` | Serial Link / Up |
| | `Se0/1/1` | RT-B-01 (`Se0/1/1`) | WAN | `fd00:0:0:2::1/64` | Serial Link / Up |
| | `Se0/2/0` | RT-M-01 (`Se0/2/0`) | WAN | `fd00:0:0:3::1/64` | Serial Link / Up |
| **RT-HL-01** | `Gi0/0/0` | SW-HL-01 (`Gi1/0/1`) | – | *Physical Trunk Link* | Trunk / Enabled |
| | `Gi0/0/0.30` | LAN (Vlan 30) | 30 | `2001:db8:2:30::1/64` | Subinterface dot1Q 30 |
| | `Gi0/0/0.40` | LAN (Vlan 40) | 40 | `2001:db8:2:40::1/64` | Subinterface dot1Q 40 |
| | `Se0/1/0` | RT-HH-01 (`Se0/1/0`) | WAN | `fd00:0:0:1::2/64` | Serial Link / Up |
| | `Se0/2/0` | RT-B-01 (`Se0/2/0`) | WAN | `fd00:0:0:4::1/64` | Serial Link / Up |
| | `Se0/1/1` | RT-M-01 (`Se0/1/0`) | WAN | `fd00:0:0:5::1/64` | Serial Link / Up |
| **RT-B-01** | `Gi0/0/0` | SW-B-01 (`Gi1/0/1`) | – | *Physical Trunk Link* | Trunk / Enabled |
| | `Gi0/0/0.50` | LAN (Vlan 50) | 50 | `2001:db8:3:50::1/64` | Subinterface dot1Q 50 |
| | `Se0/1/1` | RT-HH-01 (`Se0/1/1`) | WAN | `fd00:0:0:2::2/64` | Serial Link / Up |
| | `Se0/2/0` | RT-HL-01 (`Se0/2/0`) | WAN | `fd00:0:0:4::2/64` | Serial Link / Up |
| | `Se0/1/0` | RT-M-01 (`Se0/1/1`) | WAN | `fd00:0:0:6::1/64` | Serial Link / Up |
| **RT-M-01** | `Gi0/0/0` | SW-M-01 (`Gi1/0/1`) | – | *Physical Trunk Link* | Trunk / Enabled |
| | `Gi0/0/0.60` | LAN (Vlan 60) | 60 | `2001:db8:4:60::1/64` | Subinterface dot1Q 60 |
| | `Se0/2/0` | RT-HH-01 (`Se0/2/0`) | WAN | `fd00:0:0:3::2/64` | Serial Link / Up |
| | `Se0/1/0` | RT-HL-01 (`Se0/1/1`) | WAN | `fd00:0:0:5::2/64` | Serial Link / Up |
| | `Se0/1/1` | RT-B-01 (`Se0/1/0`) | WAN | `fd00:0:0:6::2/64` | Serial Link / Up |

### Switches (Cisco Catalyst 3650)

All switches are managed remotely using a Switched Virtual Interface (SVI) configured in VLAN A of their respective site.

| Switch | Interface | Connected Device | VLAN | Port Mode | Management IP |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **SW-HH-01** | `Gi1/0/1` | RT-HH-01 (`Gi0/0/0`) | – | Trunk | – |
| | `Gi1/0/3` | Client-HH-1 | 10 | Access | – |
| | `Gi1/0/4` | Client-HH-2 | 20 | Access | – |
| | `Vlan10` | Switch Management | 10 | SVI | `2001:db8:1:10::2/64` |
| **SW-HL-01** | `Gi1/0/1` | RT-HL-01 (`Gi0/0/0`) | – | Trunk | – |
| | `Gi1/0/3` | Client-HL-1 | 30 | Access | – |
| | `Gi1/0/4` | Client-HL-2 | 40 | Access | – |
| | `Vlan30` | Switch Management | 30 | SVI | `2001:db8:2:30::2/64` |
| **SW-B-01** | `Gi1/0/1` | RT-B-01 (`Gi0/0/0`) | – | Trunk | – |
| | `Gi1/0/3` | DNS+WEB-Server | 50 | Access | – |
| | `Vlan50` | Switch Management | 50 | SVI | `2001:db8:3:50::2/64` |
| **SW-M-01** | `Gi1/0/1` | RT-M-01 (`Gi0/0/0`) | – | Trunk | – |
| | `Gi1/0/3` | WEB-Server | 60 | Access | – |
| | `Vlan60` | Switch Management | 60 | SVI | `2001:db8:4:60::2/64` |

---

## 4. Configured Routing & Paths

To establish complete inter-site connectivity, routing was configured in two progressive stages: a static baseline configuration and a dynamic OSPFv3 configuration.

### Static Routing (Baseline Setup)

Initially, static IPv6 routing was implemented to verify physical connectivity across serial WAN links. For this stage, static next-hop routes were created using the neighboring WAN interface IPs (ULA) as next-hops.

For example, on router **RT-HH-01 (Hamburg)**, static routes to remote branches were configured as follows:
* Destination `2001:db8:2:30::/64` (Lübeck V30) via Next-Hop `fd00:0:0:1::2` (Lübeck Serial)
* Destination `2001:db8:2:40::/64` (Lübeck V40) via Next-Hop `fd00:0:0:1::2` (Lübeck Serial)
* Destination `2001:db8:3:50::/64` (Berlin V50) via Next-Hop `fd00:0:0:2::2` (Berlin Serial)
* Destination `2001:db8:4:60::/64` (Munich V60) via Next-Hop `fd00:0:0:3::2` (Munich Serial)

Similar static routing tables were written for Lübeck, Berlin, and Munich. Once dynamic routing was validated, these static routes were removed to prevent routing database conflicts.

### Dynamic Routing (OSPFv3 Production Config)

OSPFv3 is the primary routing protocol for the production environment. It runs on Process ID `42`, Area `0` (backbone), and is configured directly on the serial WAN links and the LAN subinterfaces.

OSPFv3 requires manual definitions of standard 32-bit Router-IDs. The active routing parameters are:

* **RT-HH-01:** Router ID `1.1.1.1` (Interfaces: `Se0/1/0`, `Se0/1/1`, `Se0/2/0`, `Gi0/0/0.10`, `Gi0/0/0.20`)
* **RT-HL-01:** Router ID `2.2.2.2` (Interfaces: `Se0/1/0`, `Se0/2/0`, `Se0/1/1`, `Gi0/0/0.30`, `Gi0/0/0.40`)
* **RT-B-01:** Router ID `3.3.3.3` (Interfaces: `Se0/1/1`, `Se0/2/0`, `Se0/1/0`, `Gi0/0/0.50`)
* **RT-M-01:** Router ID `4.4.4.4` (Interfaces: `Se0/2/0`, `Se0/1/0`, `Se0/1/1`, `Gi0/0/0.60`)

To prevent routing updates from flooding local user subnets, **passive-interface** rules were applied to all local LAN subinterfaces (e.g., `passive-interface GigabitEthernet0/0/0.10` on `RT-HH-01`). This secures the LAN segments and reduces CPU overhead on the routers.
