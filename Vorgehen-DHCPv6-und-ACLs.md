# DHCPv6 & Access Control Lists (ACLs)

Konfiguration der Adressverteilung an Clients sowie Absicherung des Netzverkehrs.

---

## 1. Adressvergabe (DHCPv6)

### SLAAC mit Stateless DHCPv6 (Standard-Setup an allen Standorten)
Die IP-Adresse bilden die Clients per SLAAC. Der DHCPv6-Server liefert nur DNS-Server-Adressen und Domain-Namen.

```ios
! DHCPv6 Pool anlegen
ipv6 dhcp pool HH-VLAN10-POOL
 dns-server 2001:db8:3:50::10
 domain-name streamline.de
 exit

! Am Subinterface binden und O-Flag (other-config) aktivieren
interface GigabitEthernet0/0.10
 ipv6 nd other-config-flag
 ipv6 dhcp server HH-VLAN10-POOL
 no ipv6 nd ra suppress
```

### Stateful DHCPv6 (Hamburg, VLAN 10)
Hier übernimmt der DHCP-Server die komplette Adresszuweisung (vergleichbar mit IPv4 DHCP).

```ios
! Stateful Pool erstellen
ipv6 dhcp pool HH-VLAN10-STATEFUL
 address prefix 2001:db8:1:10::/64 lifetime 86400 3600
 dns-server 2001:db8:3:50::10
 domain-name streamline.de
 exit

! Am Subinterface binden und M-Flag (managed-config) aktivieren
interface GigabitEthernet0/0.10
 ipv6 nd managed-config-flag
 ipv6 dhcp server HH-VLAN10-STATEFUL
 no ipv6 nd ra suppress
```

### DHCPv6 Relay (Doku-Zweck bei PT-Limitation)
Sollte ein zentraler DHCP-Server genutzt werden, leiten die Router die Anfragen weiter:
```ios
interface GigabitEthernet0/0.10
 ipv6 dhcp relay destination 2001:db8:3:50::10
```

---

## 2. Access Control Lists (ACLs)

### SSH-Zugriff einschränken (VTY Lines)
SSH-Zugriff auf alle Router und Switches ist nur aus dem Hamburger Netz (`2001:db8:1::/48`) gestattet.

```ios
! ACL anlegen (auf allen Geräten)
ipv6 access-list RESTRICT-SSH
 remark Erlaube SSH nur von Hamburg
 permit tcp 2001:db8:1::/48 any eq 22
 remark Blockiere alle anderen
 deny tcp any any eq 22
 ! Wichtig: Der restliche IPv6-Verkehr muss explizit erlaubt werden
 permit ipv6 any any

! ACL auf VTY anwenden
line vty 0 4
 ipv6 access-class RESTRICT-SSH in
 exit
```

### Webserver-Zugriff steuern (HTTP/HTTPS)
Für den Webserver in Berlin (`2001:db8:3:50::10`) gelten folgende Filter:
* Hamburg darf HTTP (Port 80) und HTTPS (Port 443) nutzen.
* Lübeck darf nur HTTPS (Port 443) nutzen. HTTP (80) wird für Lübeck geblockt.

```ios
! Am Webserver-Standort-Router (RT-B-01) konfigurieren
ipv6 access-list WEB-ACCESS
 remark Hamburg darf HTTP und HTTPS
 permit tcp 2001:db8:1::/48 host 2001:db8:3:50::10 eq 80
 permit tcp 2001:db8:1::/48 host 2001:db8:3:50::10 eq 443
 remark Lübeck darf nur HTTPS
 deny tcp 2001:db8:2::/48 host 2001:db8:3:50::10 eq 80
 permit tcp 2001:db8:2::/48 host 2001:db8:3:50::10 eq 443
 ! Allen restlichen IPv6-Verkehr durchlassen
 permit ipv6 any any

! Eingehend auf dem Subinterface des Webservers anwenden
interface GigabitEthernet0/0.50
 ipv6 traffic-filter WEB-ACCESS in
```

### ICMPv6-Absicherung (Echo/Ping steuern)
Wichtig: IPv6-NDP-Pakete (Neighbor Discovery) dürfen keinesfalls blockiert werden, da sonst die Kommunikation im LAN komplett zusammenbricht.

```ios
ipv6 access-list ICMP-CONTROL
 remark NDP zwingend erlauben
 permit icmp any any nd-na
 permit icmp any any nd-ns
 remark Ping (Echo Request) nur aus Hamburg erlauben
 permit icmp 2001:db8:1::/48 any echo
 permit icmp any any echo-reply
 deny icmp any any
 permit ipv6 any any
```
