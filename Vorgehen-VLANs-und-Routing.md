# VLANs & Routing

Einrichtung der Switches (VLANs, Access, Trunk) und des Routings (statisch und OSPFv3).

---

## 1. Switches & VLANs

### Konfiguration am Switch (Beispiel Hamburg: `SW-HH-01`)
```ios
! VLANs anlegen
vlan 10
 name HH-Users-A
vlan 20
 name HH-Users-B
exit

! Access-Ports zuweisen
interface FastEthernet0/1
 description Client 1 (VLAN 10)
 switchport mode access
 switchport access vlan 10
 no shutdown

interface FastEthernet0/2
 description Client 2 (VLAN 20)
 switchport mode access
 switchport access vlan 20
 no shutdown

! Trunk-Port zum Router
interface GigabitEthernet0/1
 description Uplink zu RT-HH-01
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 no shutdown

! Management SVI
interface Vlan10
 description Switch Management SVI
 ipv6 address 2001:db8:1:10::2/64
 no shutdown
```

---

## 2. Router-on-a-Stick (RT-HH-01 Subinterfaces)

```ios
! Physisches Interface aktivieren
interface GigabitEthernet0/0
 no shutdown

! Gateway für VLAN 10 (Hamburg)
interface GigabitEthernet0/0.10
 description Gateway VLAN 10 (Hamburg)
 encapsulation dot1Q 10
 ipv6 address 2001:db8:1:10::1/64
 no shutdown

! Gateway für VLAN 20 (Hamburg)
interface GigabitEthernet0/0.20
 description Gateway VLAN 20 (Hamburg)
 encapsulation dot1Q 20
 ipv6 address 2001:db8:1:20::1/64
 no shutdown
```

---

## 3. Statisches Routing

Jeder Router benötigt statische Routen für alle nicht direkt angeschlossenen Netze. Als Next-Hop werden die ULA-Adressen der Nachbar-Interfaces verwendet.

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

### RT-M-01 (München)
```ios
ipv6 route 2001:db8:1:10::/64 fd00::3:1
ipv6 route 2001:db8:1:20::/64 fd00::3:1
ipv6 route 2001:db8:2:30::/64 fd00::5:1
ipv6 route 2001:db8:2:40::/64 fd00::5:1
ipv6 route 2001:db8:3:50::/64 fd00::6:1
```

---

## 4. OSPFv3 Konfiguration

Die Migration von statischem Routing auf OSPFv3 erfolgt schrittweise: OSPFv3 konfigurieren, Nachbarschaften abwarten und anschließend die statischen Routen entfernen.

### Router-ID-Verteilung (manuelle Zuweisung)
* `RT-HH-01`: `1.1.1.1`
* `RT-HL-01`: `2.2.2.2`
* `RT-B-01`: `3.3.3.3`
* `RT-M-01`: `4.4.4.4`

### Beispiel für RT-HH-01 (Hamburg)
```ios
! 1. OSPFv3 Prozess 42 starten und ID setzen
ipv6 router ospf 42
 router-id 1.1.1.1
 ! Verhindert OSPF-Hellos im Client-LAN
 passive-interface GigabitEthernet0/0.10
 passive-interface GigabitEthernet0/0.20
 exit

! 2. Auf WAN-Schnittstellen aktivieren
interface Serial0/1/0
 ipv6 ospf 42 area 0

interface Serial0/1/1
 ipv6 ospf 42 area 0

interface Serial0/2/0
 ipv6 ospf 42 area 0

! 3. Auf LAN-Subinterfaces aktivieren
interface GigabitEthernet0/0.10
 ipv6 ospf 42 area 0

interface GigabitEthernet0/0.20
 ipv6 ospf 42 area 0
```

### OSPFv3 auf den anderen Routern
Die Einrichtung erfolgt analog auf allen Geräten (OSPFv3-Prozess starten, jeweilige Router-ID setzen, Client-Schnittstellen als `passive-interface` eintragen und alle beteiligten Schnittstellen mit `ipv6 ospf 42 area 0` versehen).

### Statische Routen entfernen (Beispiel Hamburg)
Sobald die Nachbarschaften stehen, die alten statischen Einträge löschen:
```ios
no ipv6 route 2001:db8:2:30::/64 fd00::1:2
no ipv6 route 2001:db8:2:40::/64 fd00::1:2
no ipv6 route 2001:db8:3:50::/64 fd00::2:2
no ipv6 route 2001:db8:4:60::/64 fd00::3:2
```
