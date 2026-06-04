# Vorgehen: VLANs & Routing

Dieses Kapitel dokumentiert das Vorgehen zur Konfiguration von VLANs, Switches, Inter-VLAN-Routing (Router-on-a-Stick) sowie die Einrichtung des Routings (zuerst statisch, danach Migration auf OSPFv3).

---

## 1. VLAN- & Switch-Konfiguration

Zur Trennung der logischen Netze werden VLANs eingerichtet. Das Gateway befindet sich auf dem Router (Router-on-a-Stick). Der Switch benötigt für die Administration ein Interface im Management-VLAN (SVI).

### A. Konfiguration am Switch (Beispiel Hamburg: `SW-HH-01`)
```ios
! 1. VLANs definieren
vlan 10
 name HH-Users-A
vlan 20
 name HH-Users-B
exit

! 2. Access-Ports zuweisen (Clients)
interface FastEthernet0/1
 description PC-Client-1 in VLAN 10
 switchport mode access
 switchport access vlan 10
 no shutdown

interface FastEthernet0/2
 description PC-Client-2 in VLAN 20
 switchport mode access
 switchport access vlan 20
 no shutdown

! 3. Trunk-Link zum Router konfigurieren
interface GigabitEthernet0/1
 description Uplink zu RT-HH-01
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 no shutdown

! 4. Management-SVI einrichten (Switch-Administration)
interface Vlan10
 description Switch Management IPv6
 ipv6 address 2001:db8:1:10::2/64
 no shutdown
```

---

## 2. Router-on-a-Stick (RT-HH-01 Subinterfaces)

Der Router bündelt den Datenverkehr der verschiedenen VLANs über ein einziges physisches Interface. Dazu werden logische Subinterfaces erstellt und mit dem 802.1Q-Tag des entsprechenden VLANs versehen.

```ios
! Physisches Interface aktivieren
interface GigabitEthernet0/0
 no shutdown

! Subinterface für VLAN 10 (HH-Users-A)
interface GigabitEthernet0/0.10
 description Gateway für VLAN 10 (Hamburg)
 encapsulation dot1Q 10
 ipv6 address 2001:db8:1:10::1/64
 no shutdown

! Subinterface für VLAN 20 (HH-Users-B)
interface GigabitEthernet0/0.20
 description Gateway für VLAN 20 (Hamburg)
 encapsulation dot1Q 20
 encapsulation dot1Q 20
 ipv6 address 2001:db8:1:20::1/64
 no shutdown
```

---

## 3. Statisches Routing (Basis-Umsetzung)

Vor dem Dynamic Routing wird zur Verifikation die statische Wegewahl konfiguriert. Jeder Router benötigt Routen für alle Netze, die nicht direkt an ihn angeschlossen sind. Die Next-Hop-Adressen sind die ULA-WAN-Schnittstellen der Nachbarrouter.

### RT-HH-01 (Hamburg)
```ios
! Routen nach Lübeck (V30 & V40)
ipv6 route 2001:db8:2:30::/64 fd00::1:2
ipv6 route 2001:db8:2:40::/64 fd00::1:2

! Route nach Berlin (V50)
ipv6 route 2001:db8:3:50::/64 fd00::2:2

! Route nach München (V60)
ipv6 route 2001:db8:4:60::/64 fd00::3:2
```

### RT-HL-01 (Lübeck)
```ios
! Routen nach Hamburg (V10 & V20)
ipv6 route 2001:db8:1:10::/64 fd00::1:1
ipv6 route 2001:db8:1:20::/64 fd00::1:1

! Route nach Berlin (V50)
ipv6 route 2001:db8:3:50::/64 fd00::4:2

! Route nach München (V60)
ipv6 route 2001:db8:4:60::/64 fd00::5:2
```

### RT-B-01 (Berlin)
```ios
! Routen nach Hamburg (V10 & V20)
ipv6 route 2001:db8:1:10::/64 fd00::2:1
ipv6 route 2001:db8:1:20::/64 fd00::2:1

! Routen nach Lübeck (V30 & V40)
ipv6 route 2001:db8:2:30::/64 fd00::4:1
ipv6 route 2001:db8:2:40::/64 fd00::4:1

! Route nach München (V60)
ipv6 route 2001:db8:4:60::/64 fd00::6:2
```

### RT-M-01 (München)
```ios
! Routen nach Hamburg (V10 & V20)
ipv6 route 2001:db8:1:10::/64 fd00::3:1
ipv6 route 2001:db8:1:20::/64 fd00::3:1

! Routen nach Lübeck (V30 & V40)
ipv6 route 2001:db8:2:30::/64 fd00::5:1
ipv6 route 2001:db8:2:40::/64 fd00::5:1

! Route nach Berlin (V50)
ipv6 route 2001:db8:3:50::/64 fd00::6:1
```

---

## 4. OSPFv3 (Dynamic Routing)

Um das statische Routing abzulösen, wird OSPFv3 implementiert. Dies ermöglicht eine automatische Routenfindung und Ausfallsicherheit (bei Ausfall einer WAN-Strecke ermittelt OSPFv3 alternative Pfade über andere Standorte).

### A. Migrations-Reihenfolge
1. OSPFv3 vollständig auf allen Geräten konfigurieren und Nachbarschaften abwarten.
2. Statische Routen entfernen, sobald die Routing-Tabelle die OSPF-Routen (gekennzeichnet mit `OI` für Inter-Area oder `O` für Intra-Area) anzeigt.

### B. Router-ID-Verteilung
Da in diesem Netz keine IPv4-Adressen aktiv sind, muss die 32-Bit-Router-ID zwingend manuell vergeben werden:
* `RT-HH-01`: `1.1.1.1`
* `RT-HL-01`: `2.2.2.2`
* `RT-B-01`: `3.3.3.3`
* `RT-M-01`: `4.4.4.4`

### C. OSPFv3 Konfiguration am Beispiel `RT-HH-01`
```ios
! 1. OSPFv3-Prozess starten und Router-ID zuweisen (Prozess-ID 42)
ipv6 router ospf 42
 router-id 1.1.1.1
 ! LAN-Schnittstellen auf passiv setzen (keine OSPF-Pakete zum Client)
 passive-interface GigabitEthernet0/0.10
 passive-interface GigabitEthernet0/0.20
 exit

! 2. OSPFv3 auf den WAN-Interfaces aktivieren (Area 0)
interface Serial0/1/0
 ipv6 ospf 42 area 0

interface Serial0/1/1
 ipv6 ospf 42 area 0

interface Serial0/2/0
 ipv6 ospf 42 area 0

! 3. OSPFv3 auf den LAN-Subinterfaces aktivieren (um die Netze zu announcen)
interface GigabitEthernet0/0.10
 ipv6 ospf 42 area 0

interface GigabitEthernet0/0.20
 ipv6 ospf 42 area 0
```

### D. OSPFv3 Konkonfiguration auf den übrigen Routern (Analog)
*Auf allen anderen Routern wird OSPF ebenfalls gestartet, die jeweilige ID eingetragen, passive Interfaces definiert und auf allen Interfaces (WAN und LAN-Subinterfaces) mit `ipv6 ospf 42 area 0` zugewiesen.*

### E. Entfernen der statischen Routen (Beispiel Hamburg)
Sobald `show ipv6 ospf neighbor` alle Nachbarschaften anzeigt, können die statischen Routen gelöscht werden:
```ios
no ipv6 route 2001:db8:2:30::/64 fd00::1:2
no ipv6 route 2001:db8:2:40::/64 fd00::1:2
no ipv6 route 2001:db8:3:50::/64 fd00::2:2
no ipv6 route 2001:db8:4:60::/64 fd00::3:2
```
