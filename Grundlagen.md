# Grundlagen

Zusammenfassung der wichtigsten Konzepte, die für die IPv6-Migration und Konfiguration notwendig sind.

---

## 1. IPv6-Adresstypen

Für das Projekt werden drei Adresstypen verwendet:

### Global Unicast Address (GUA)
* **Bereich:** `2000::/3` (simuliert aus `2001:db8::/32`)
* **Verwendung:** Entspricht öffentlichen IPv4-Adressen. Weltweit eindeutig und im Internet routingfähig.
* **Aufbau:** Besteht aus globalem Routing-Präfix, Subnetz-ID und Interface-ID (Host-Anteil, /64).

### Unique Local Address (ULA)
* **Bereich:** `fc00::/7` (praktisch `fd00::/8`)
* **Verwendung:** Entspricht privaten IPv4-Bereichen (RFC 1918). Wird nur intern geroutet, nicht im öffentlichen Internet.
* **Einsatz:** WAN-Verbindungen (serielle Punkt-zu-Punkt-Strecken).

### Link-Local Address (LLA)
* **Bereich:** `fe80::/10`
* **Verwendung:** Wird auf jedem IPv6-Interface automatisch generiert. Nur im eigenen Layer-2-Segment gültig.
* **Einsatz:** Wichtig für NDP (Neighbor Discovery Protocol) und als Next-Hop-Adresse für Routing-Protokolle wie OSPFv3.

---

## 2. IP-Vergabe (SLAAC vs. DHCPv6)

Die Verteilung der IP-Adressen an Clients wird über Router Advertisements (RA) gesteuert:

* **SLAAC (Stateless Address Autoconfiguration):**
  * Der Client lauscht auf RAs, nimmt das /64-Präfix und generiert die Interface-ID selbst (per EUI-64 oder zufällig).
  * Kein DHCP-Server notwendig.

* **Stateless DHCPv6 (SLAAC + DHCPv6):**
  * Der Client holt sich seine IP-Adresse und das Default Gateway über SLAAC.
  * DNS-Server und andere Optionen holt er sich von einem DHCPv6-Server.
  * **Flags in RA:** `other-config-flag` (O-Flag) = 1, `managed-config-flag` (M-Flag) = 0.

* **Stateful DHCPv6:**
  * Der Client bezieht IP-Adresse und DNS-Daten komplett vom DHCPv6-Server (ähnlich wie bei IPv4).
  * **Flags in RA:** `managed-config-flag` (M-Flag) = 1.

---

## 3. OSPFv3

OSPFv3 ist die IPv6-Version des Link-State-Routing-Protokolls. Wichtigste Unterschiede zu OSPFv2 (IPv4):
* **Nachbarschaft über Links:** OSPFv3 läuft pro Link, nicht pro IP-Subnetz.
* **Next Hop:** Link-Local-Adressen (`fe80::`) werden als Next-Hop für den Aufbau und das Routing genutzt.
* **Router-ID:** Da im Netz keine IPv4-Adressen aktiv sind, muss die 32-Bit-Router-ID (in IPv4-Notation, z.B. `1.1.1.1`) zwingend manuell gesetzt werden. Ohne ID startet der OSPF-Prozess nicht.

---

## 4. Access Control Lists (ACLs)

IPv6-Access-Lists filtern Verkehr nach Quell-/Zieladresse und Port. Besonderheiten:
* **Implizite ND-Freigaben:** Am Ende jeder IPv6-ACL sind NDP-Pakete (`permit icmp any any nd-na` und `permit icmp any any nd-ns`) automatisch erlaubt. Dadurch wird verhindert, dass eine ACL die ARP-ähnliche Adressauflösung blockiert.
* **Explicit Permit:** Nach den ND-Freigaben greift das implizite `deny ipv6 any any`. Will man Verkehr erlauben, muss am Ende der ACL zwingend ein `permit ipv6 any any` stehen.
* **Zuweisung:** Wird mit `ipv6 traffic-filter [Name] [in|out]` auf Interfaces angewendet.
