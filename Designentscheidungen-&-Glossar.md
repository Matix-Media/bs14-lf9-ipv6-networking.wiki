# Designentscheidungen & Glossar

Erklärungen zu den gewählten Netzwerkkomponenten und Begriffen des Projekts.

---

## 1. Hardware-Auswahl

* **Cisco ISR 4331 Router:**  
  Ausgewählt als Standard-Router für die Standorte. Er bietet native Unterstützung für IPv6 (Routing, NDP, ACLs) direkt in der Hardware (ASICs), was Performanceverluste verhindert. Er verfügt zudem über die notwendigen Gigabit- und seriellen Interfaces.
* **Cisco Catalyst 3650 Switches:**  
  Diese Multilayer-Switches (Layer 3) ermöglichen es, VLANs und 802.1Q-Trunking einzurichten und gleichzeitig Management-Schnittstellen (SVIs) direkt mit IPv6-Adressen für SSH-Verbindungen zu konfigurieren.
* **Serielle Leitungen (WAN):**  
  In Packet Tracer sind serielle Verbindungen der einfachste Weg, um direkte Punkt-zu-Punkt-WAN-Strecken ohne Tunnel-Protokolle zu simulieren. Dies zwingt zu sauberem Routing.

---

## 2. Protokolle und Mechanismen

* **OSPFv3 vs. Statisches Routing:**  
  Bei 4 vollvermaschten Standorten (Full-Mesh) wäre statisches Routing fehleranfällig und bietet keine Redundanz bei Leitungsausfällen. OSPFv3 berechnet Pfade dynamisch. Fällt eine serielle Leitung aus, leitet OSPFv3 den Verkehr automatisch über einen anderen Standort um.
* **SLAAC mit Stateless DHCPv6:**  
  SLAAC verringert die Last auf den Servern, da Clients ihre IP-Adresse selbst bilden. Da SLAAC standardmäßig keine DNS-Server-IPs verteilt, nutzen wir Stateless DHCPv6: Der Client generiert seine IP per SLAAC, fragt aber DNS-Server und Domain-Name beim DHCP-Server ab.
* **Stateful DHCPv6 in Hamburg:**  
  In Hamburg wird Stateful DHCPv6 zur administrativen Kontrolle eingesetzt. Damit vergibt der DHCP-Server feste IP-Adressen an Clients, was eine genaue Zuordnung von Client-IPs zu MAC-Adressen in den Logs ermöglicht (Auditing).
* **IPv6 ACLs:**  
  IPv6 verzichtet auf NAT. Jeder Client hat eine global erreichbare IP-Adresse (GUA). ACLs sind daher unverzichtbar, um unerwünschten Zugriff direkt an den Schnittstellen zu blockieren.

---

## 3. Glossar

* **Präfixlänge:**  
  Gibt an, wie viele Bits einer IPv6-Adresse (128 Bit) das Netzwerk definieren (z.B. `/64` bedeutet: 64 Bit Netz-ID, 64 Bit Host-ID).
* **GUA (Global Unicast Address):**  
  Eine öffentliche IPv6-Adresse (meist ab `2000::/3`), die global im Internet geroutet wird.
* **ULA (Unique Local Address):**  
  Eine private IPv6-Adresse (ab `fd00::/8`), vergleichbar mit privaten IPv4-Netzen (RFC 1918). Sie wird intern geroutet, aber nicht im Internet.
* **LLA (Link-Local Address):**  
  Schnittstellen-Adresse (ab `fe80::`), die nur im eigenen physikalischen Netzsegment gültig ist. Wichtig für NDP und als Next-Hop für Routing-Protokolle.
* **NDP (Neighbor Discovery Protocol):**  
  Ersetzt ARP bei IPv6. Nutzt ICMPv6 für die MAC-Adressauflösung, das Finden von Routern und den DAD (Duplicate Address Detection) Test.
* **Trunk / 802.1Q:**  
  Eine Verbindung zwischen Switch und Router, die Verkehr für mehrere VLANs gleichzeitig überträgt. Die Pakete werden mit VLAN-Tags (802.1Q) versehen.
* **Router-on-a-Stick:**  
  Routing-Verfahren, bei dem ein physisches Interface des Routers in mehrere logische Subinterfaces unterteilt wird, um Verkehr zwischen VLANs weiterzuleiten.
