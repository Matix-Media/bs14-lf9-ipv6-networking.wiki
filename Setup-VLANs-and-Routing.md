# VLANs & Routing

Configuration steps for switches (VLANs, access ports, trunks) and routing (static and dynamic OSPFv3).

---

## 1. Switches & VLANs

### Configuration on Switch (Example for Hamburg: `SW-HH-01`)
```ios
! Create VLANs
vlan 10
 name HH-Users-A
vlan 20
 name HH-Users-B
exit

! Assign Access Ports to clients
interface FastEthernet0/1
 description PC-Client 1 (VLAN 10)
 switchport mode access
 switchport access vlan 10
 no shutdown

interface FastEthernet0/2
 description PC-Client 2 (VLAN 20)
 switchport mode access
 switchport access vlan 20
 no shutdown

! Configure Trunk Port to router
interface GigabitEthernet0/1
 description Uplink to RT-HH-01
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 no shutdown

! Configure Management SVI
interface Vlan10
 description Switch Management SVI
 ipv6 address 2001:db8:1:10::2/64
 no shutdown
```

---

## 2. Router-on-a-Stick (RT-HH-01 Subinterfaces)

Configure virtual subinterfaces on the router's physical LAN interface to route traffic between VLANs:

```ios
! Enable physical interface
interface GigabitEthernet0/0
 no shutdown

! Subinterface for VLAN 10 (HH-Users-A)
interface GigabitEthernet0/0.10
 description Gateway VLAN 10 (Hamburg)
 encapsulation dot1Q 10
 ipv6 address 2001:db8:1:10::1/64
 no shutdown

! Subinterface for VLAN 20 (HH-Users-B)
interface GigabitEthernet0/0.20
 description Gateway VLAN 20 (Hamburg)
 encapsulation dot1Q 20
 ipv6 address 2001:db8:1:20::1/64
 no shutdown
```

---

## 3. Static Routing

Every router needs static routes for all networks not directly connected to it. Use the ULA addresses of the neighboring interfaces as next-hop destinations.

### RT-HH-01 (Hamburg)
```ios
ipv6 route 2001:db8:2:30::/64 fd00::1:2
ipv6 route 2001:db8:2:40::/64 fd00::1:2
ipv6 route 2001:db8:3:50::/64 fd00::2:2
ipv6 route 2001:db8:4:60::/64 fd00::3:2
```

### RT-HL-01 (Lübeck)
```ios
ipv6 route 2001:db8:1:10::/64 fd00::1:1
ipv6 route 2001:db8:1:20::/64 fd00::1:1
ipv6 route 2001:db8:3:50::/64 fd00::4:2
ipv6 route 2001:db8:4:60::/64 fd00::5:2
```

### RT-B-01 (Berlin)
```ios
ipv6 route 2001:db8:1:10::/64 fd00::2:1
ipv6 route 2001:db8:1:20::/64 fd00::2:1
ipv6 route 2001:db8:2:30::/64 fd00::4:1
ipv6 route 2001:db8:2:40::/64 fd00::4:1
ipv6 route 2001:db8:4:60::/64 fd00::6:2
```

### RT-M-01 (Munich)
```ios
ipv6 route 2001:db8:1:10::/64 fd00::3:1
ipv6 route 2001:db8:1:20::/64 fd00::3:1
ipv6 route 2001:db8:2:30::/64 fd00::5:1
ipv6 route 2001:db8:2:40::/64 fd00::5:1
ipv6 route 2001:db8:3:50::/64 fd00::6:1
```

---

## 4. OSPFv3 Configuration

To migrate to dynamic routing: configure OSPFv3 on all routers, verify that neighbors are found, and then delete the old static routes.

### Router ID Allocation (Required)
* `RT-HH-01`: `1.1.1.1`
* `RT-HL-01`: `2.2.2.2`
* `RT-B-01`: `3.3.3.3`
* `RT-M-01`: `4.4.4.4`

### Example for RT-HH-01 (Hamburg)
```ios
! 1. Start OSPFv3 process 42 and set the Router ID
ipv6 router ospf 42
 router-id 1.1.1.1
 ! Stop OSPF messages from being sent to local client LANs
 passive-interface GigabitEthernet0/0.10
 passive-interface GigabitEthernet0/0.20
 exit

! 2. Enable OSPFv3 on WAN interfaces (Area 0)
interface Serial0/1/0
 ipv6 ospf 42 area 0

interface Serial0/1/1
 ipv6 ospf 42 area 0

interface Serial0/2/0
 ipv6 ospf 42 area 0

! 3. Enable OSPFv3 on LAN subinterfaces to advertise local networks
interface GigabitEthernet0/0.10
 ipv6 ospf 42 area 0

interface GigabitEthernet0/0.20
 ipv6 ospf 42 area 0
```

### OSPFv3 on other Routers
Configure OSPFv3 on all other routers similarly (start process, set Router ID, add `passive-interface` settings for LANs, and run `ipv6 ospf 42 area 0` under all active interfaces).

### Remove Static Routes (Example for Hamburg)
Once the OSPF neighbor relationships are established, delete the static routes:
```ios
no ipv6 route 2001:db8:2:30::/64 fd00::1:2
no ipv6 route 2001:db8:2:40::/64 fd00::1:2
no ipv6 route 2001:db8:3:50::/64 fd00::2:2
no ipv6 route 2001:db8:4:60::/64 fd00::3:2
```
