# Vorgehen: DHCPv6 & ACLs

Dieses Kapitel behandelt die Konfiguration der Adresszuweisung an Endgeräte sowie die Implementierung von Sicherheitsfiltern (Access Control Lists) im IPv6-Netzwerk.

---

## 1. DHCPv6 & SLAAC Adresszuweisung

Für die Adressverteilung an Clients werden zwei unterschiedliche Szenarien umgesetzt.

### A. SLAAC mit Stateless DHCPv6 (Standard-Verfahren an allen Standorten)
Die Clients bilden ihre IPv6-Adresse selbst (SLAAC). Der DHCPv6-Server liefert nur zusätzliche Konfigurationen wie die IP des DNS-Servers und den Domain-Namen.

```ios
! 1. DHCPv6-Pool anlegen
ipv6 dhcp pool HH-VLAN10-POOL
 dns-server 2001:db8:3:50::10
 domain-name streamline.de
 exit

! 2. Pool an Interface binden und O-Flag aktivieren (other-config-flag)
interface GigabitEthernet0/0.10
 ipv6 nd other-config-flag
 ipv6 dhcp server HH-VLAN10-POOL
 ! Sicherstellen, dass RAs gesendet werden
 no ipv6 nd ra suppress
```

### B. Stateful DHCPv6 (Zusatz-Verfahren in Hamburg VLAN 10)
Hier vergibt der DHCPv6-Server sowohl die IPv6-Adresse als auch die DNS-Daten. Über das Router Advertisement erfährt der Client nur noch das Default Gateway.

```ios
! 1. DHCPv6-Pool für Stateful Adressvergabe anlegen (inkl. Lease-Zeiten)
ipv6 dhcp pool HH-VLAN10-STATEFUL
 address prefix 2001:db8:1:10::/64 lifetime 86400 3600
 dns-server 2001:db8:3:50::10
 domain-name streamline.de
 exit

! 2. Pool an Interface binden und M-Flag aktivieren (managed-config-flag)
interface GigabitEthernet0/0.10
 ipv6 nd managed-config-flag
 ipv6 dhcp server HH-VLAN10-STATEFUL
 no ipv6 nd ra suppress
```

### C. Zentraler DHCPv6 (Relay)
Wird ein zentraler DHCPv6-Server (z.B. in Berlin) genutzt, leiten die lokalen Router die Anfragen weiter (Relay).
*Hinweis zur PT-Limitation:* Da Packet Tracer 9.0 Einschränkungen bei IPv6-Relay aufweist, sollte diese Konfiguration in der Praxis wie folgt aussehen, ist jedoch in der Simulation ggf. nicht vollständig funktionsfähig:
```ios
! Am lokalen Router-Subinterface:
interface GigabitEthernet0/0.10
 ipv6 dhcp relay destination 2001:db8:3:50::10
```

---

## 2. Access Control Lists (ACLs)

Sicherheitsregeln werden mittels IPv6-Access-Lists definiert und an Schnittstellen angewendet.

### A. MUST 1: SSH-Zugriff nur aus Hamburg erlauben
Der SSH-Zugriff auf die VTY-Lines aller Router und Switches darf ausschließlich aus dem Hamburger Subnetz `2001:db8:1::/48` erfolgen.

```ios
! ACL definieren (auf allen Geräten)
ipv6 access-list RESTRICT-SSH
 remark Erlaube SSH aus Hamburg
 permit tcp 2001:db8:1::/48 any eq 22
 remark Blockiere SSH von überall sonst
 deny tcp any any eq 22
 remark Erlaube den gesamten restlichen Verkehr (wichtig!)
 permit ipv6 any any

! ACL auf VTY-Lines anwenden
line vty 0 4
 ipv6 access-class RESTRICT-SSH in
 exit
```

### B. MUST 2: Web-Zugriff (HTTP/HTTPS) einschränken
Regelwerk für den Zugriff auf den Webserver in Berlin (`2001:db8:3:50::10`):
* Hamburg darf über HTTP (Port 80) und HTTPS (Port 443) zugreifen.
* Lübeck darf ausschließlich über HTTPS (Port 443) zugreifen. HTTP ist verboten.

```ios
! ACL am Webserver-Standort-Router (RT-B-01) anlegen
ipv6 access-list WEB-ACCESS
 remark Hamburg darf HTTP (Port 80) und HTTPS (Port 443)
 permit tcp 2001:db8:1::/48 host 2001:db8:3:50::10 eq 80
 permit tcp 2001:db8:1::/48 host 2001:db8:3:50::10 eq 443
 remark Lübeck darf nur HTTPS (Port 443), kein HTTP
 deny tcp 2001:db8:2::/48 host 2001:db8:3:50::10 eq 80
 permit tcp 2001:db8:2::/48 host 2001:db8:3:50::10 eq 443
 remark Allen anderen Verkehr durchlassen
 permit ipv6 any any

! ACL eingehend auf dem LAN-Subinterface des Webservers anwenden
interface GigabitEthernet0/0.50
 ipv6 traffic-filter WEB-ACCESS in
```

### C. SHOULD: ICMPv6 kontrollieren & absichern
Um ICMPv6 (wichtig für IPv6-Neighbor Discovery) nicht zu unterbrechen, aber Pings einzuschränken:

```ios
ipv6 access-list ICMP-CONTROL
 remark Erlaube NDP (Neighbor Discovery) zwingend
 permit icmp any any nd-na
 permit icmp any any nd-ns
 remark Erlaube Echo Request (Ping) nur aus Hamburg
 permit icmp 2001:db8:1::/48 any echo
 permit icmp any any echo-reply
 remark Blockiere restliche ICMP-Typen
 deny icmp any any
 permit ipv6 any any
```
> [!CAUTION]
> Blockieren Sie niemals NDP (Typ 135/136) in einer IPv6 ACL. Ohne diese Nachrichten können IPv6-Geräte ihre Nachbarn nicht auflösen und die L2/L3-Zuordnung bricht zusammen (kein Datenfluss möglich).
