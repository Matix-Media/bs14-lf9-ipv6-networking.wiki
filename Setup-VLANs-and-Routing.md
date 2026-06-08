# VLANs & Routing

Configuration steps for switches (VLAN creation, access ports, trunk lines) and routing (Router-on-a-Stick subinterfaces, baseline static routing, and dynamic OSPFv3 routing).

---

## 1. Switches & VLANs

Configure the Layer 2/3 Catalyst 3650 switches. Assign user ports to their respective VLANs and establish a trunk port to the router.

### Example for Hamburg (`SW-HH-01`)
```ios
! Create VLANs
vlan 10
 name HH-Users-A
vlan 20
 name HH-Users-B
exit

! Access ports for clients (Catalyst 3650 ports)
interface GigabitEthernet1/0/3
 description Client VLAN10
 switchport mode access
 switchport access vlan 10
 no shutdown

interface GigabitEthernet1/0/4
 description Client VLAN20
 switchport mode access
 switchport access vlan 20
 no shutdown

! Trunk port to the router RT-HH-01
interface GigabitEthernet1/0/1
 description Trunk to RT-HH-01
 switchport mode trunk
 no shutdown

! Switch Management SVI
interface Vlan10
 ipv6 address 2001:db8:1:10::2/64
 no shutdown
exit

! Default route so the switch is reachable for SSH management from other subnets
ipv6 route ::/0 2001:db8:1:10::1
```

### Server Sites: Berlin & Munich (Single VLAN, Simplified)

Verify the exact port connected to the server. Assign it to the correct VLAN:

```ios
! SW-B-01 (Berlin)
vlan 50
 name B-Server
exit
interface GigabitEthernet1/0/3   ! Check the server port in Packet Tracer!
 switchport mode access
 switchport access vlan 50
 no shutdown
interface GigabitEthernet1/0/1
 switchport mode trunk
 switchport trunk allowed vlan 50
 no shutdown

! SW-M-01 (Munich)
vlan 60
 name M-Server
exit
interface GigabitEthernet1/0/3   ! Check the server port in Packet Tracer!
 switchport mode access
 switchport access vlan 60
 no shutdown
interface GigabitEthernet1/0/1
 switchport mode trunk
 switchport trunk allowed vlan 60
 no shutdown
```

> [!WARNING]
> Always run `show vlan brief` and `show interfaces trunk` on the switches to confirm that the ports are assigned to the correct VLAN and that the trunk is active. If a port is in VLAN 1, the client will not reach the router gateway.

---

## 2. Router-on-a-Stick (Router Subinterfaces)

Configure virtual subinterfaces on the router's physical LAN interface (`GigabitEthernet0/0/0`) using 802.1Q encapsulation.

### Subinterfaces for all Standouts

```ios
! RT-HH-01 (Hamburg)
interface GigabitEthernet0/0/0.10
 description Gateway VLAN10
 encapsulation dot1Q 10
 ipv6 address 2001:db8:1:10::1/64
 no shutdown

interface GigabitEthernet0/0/0.20
 description Gateway VLAN20
 encapsulation dot1Q 20
 ipv6 address 2001:db8:1:20::1/64
 no shutdown

! RT-HL-01 (Lübeck)
interface GigabitEthernet0/0/0.30
 description Gateway VLAN30
 encapsulation dot1Q 30
 ipv6 address 2001:db8:2:30::1/64
 no shutdown

interface GigabitEthernet0/0/0.40
 description Gateway VLAN40
 encapsulation dot1Q 40
 ipv6 address 2001:db8:2:40::1/64
 no shutdown

! RT-B-01 (Berlin)
interface GigabitEthernet0/0/0.50
 description Gateway VLAN50
 encapsulation dot1Q 50
 ipv6 address 2001:db8:3:50::1/64
 no shutdown

! RT-M-01 (Munich)
interface GigabitEthernet0/0/0.60
 description Gateway VLAN60
 encapsulation dot1Q 60
 ipv6 address 2001:db8:4:60::1/64
 no shutdown
```

---

## 3. Static Routing (Baseline)

Before configuring dynamic routing, set up static routes to establish a baseline connectivity. Use the ULA address of the neighboring serial WAN interface as the Next-Hop.

### RT-HH-01 (Hamburg)
```ios
! → Lübeck via Se0/1/0
ipv6 route 2001:db8:2:30::/64 fd00:0:0:1::2
ipv6 route 2001:db8:2:40::/64 fd00:0:0:1::2
! → Berlin via Se0/1/1
ipv6 route 2001:db8:3:50::/64 fd00:0:0:2::2
! → Munich via Se0/2/0
ipv6 route 2001:db8:4:60::/64 fd00:0:0:3::2
```

### RT-HL-01 (Lübeck)
```ios
! → Hamburg via Se0/1/0
ipv6 route 2001:db8:1:10::/64 fd00:0:0:1::1
ipv6 route 2001:db8:1:20::/64 fd00:0:0:1::1
! → Berlin via Se0/2/0
ipv6 route 2001:db8:3:50::/64 fd00:0:0:4::2
! → Munich via Se0/1/1
ipv6 route 2001:db8:4:60::/64 fd00:0:0:5::2
```

### RT-B-01 (Berlin)
```ios
! → Hamburg via Se0/1/1
ipv6 route 2001:db8:1:10::/64 fd00:0:0:2::1
ipv6 route 2001:db8:1:20::/64 fd00:0:0:2::1
! → Lübeck via Se0/2/0
ipv6 route 2001:db8:2:30::/64 fd00:0:0:4::1
ipv6 route 2001:db8:2:40::/64 fd00:0:0:4::1
! → Munich via Se0/1/0
ipv6 route 2001:db8:4:60::/64 fd00:0:0:6::2
```

### RT-M-01 (Munich)
```ios
! → Hamburg via Se0/2/0
ipv6 route 2001:db8:1:10::/64 fd00:0:0:3::1
ipv6 route 2001:db8:1:20::/64 fd00:0:0:3::1
! → Lübeck via Se0/1/0
ipv6 route 2001:db8:2:30::/64 fd00:0:0:5::1
ipv6 route 2001:db8:2:40::/64 fd00:0:0:5::1
! → Berlin via Se0/1/1
ipv6 route 2001:db8:3:50::/64 fd00:0:0:6::1
```

---

## 4. OSPFv3 Configuration

OSPFv3 replaces the static routes. It runs on Area `0` and uses Process ID `42`. You must manually define a 32-bit Router-ID (formatted like an IPv4 address).

### OSPFv3 Router & Interface Overview
| Router | Router ID | WAN Interfaces in OSPF |
| :--- | :--- | :--- |
| **RT-HH-01** | `1.1.1.1` | `Se0/1/0`, `Se0/1/1`, `Se0/2/0` |
| **RT-HL-01** | `2.2.2.2` | `Se0/1/0`, `Se0/2/0`, `Se0/1/1` |
| **RT-B-01** | `3.3.3.3` | `Se0/1/1`, `Se0/2/0`, `Se0/1/0` |
| **RT-M-01** | `4.4.4.4` | `Se0/2/0`, `Se0/1/0`, `Se0/1/1` |

### Step-by-Step Configuration on RT-HH-01
```ios
! 1. Start OSPFv3 process and assign Router ID
ipv6 router ospf 42
 router-id 1.1.1.1
 ! Best Practice: Prevent OSPF advertisements from being sent to local user LANs
 passive-interface GigabitEthernet0/0/0.10
 passive-interface GigabitEthernet0/0/0.20
 exit

! 2. Enable OSPFv3 on WAN serial interfaces
interface Serial0/1/0
 ipv6 ospf 42 area 0
interface Serial0/1/1
 ipv6 ospf 42 area 0
interface Serial0/2/0
 ipv6 ospf 42 area 0

! 3. Enable OSPFv3 on LAN subinterfaces to advertise site prefixes
interface GigabitEthernet0/0/0.10
 ipv6 ospf 42 area 0
interface GigabitEthernet0/0/0.20
 ipv6 ospf 42 area 0
```
*(Configure the other three routers in the exact same manner using their respective Router IDs and subinterface numbers.)*

### Step 5 – Remove Static Routes
Once OSPF neighbor adjacencies are established (verify with `show ipv6 ospf neighbor`), **you must delete the static routes** to ensure only dynamic routing is active.

```ios
! Example for RT-HH-01
no ipv6 route 2001:db8:2:30::/64 fd00:0:0:1::2
no ipv6 route 2001:db8:2:40::/64 fd00:0:0:1::2
no ipv6 route 2001:db8:3:50::/64 fd00:0:0:2::2
no ipv6 route 2001:db8:4:60::/64 fd00:0:0:3::2
```

> [!TIP]
> After configuring OSPFv3, wait **30 to 60 seconds** for the routing table to converge before running pings or troubleshooting.
