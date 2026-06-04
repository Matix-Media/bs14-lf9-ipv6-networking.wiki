# Designentscheidungen & Fachbegriffe (Glossar)

Dieses Dokument erläutert die Auswahl der Netzwerk-Hardware und -Mechanismen für das Streamline-Projekt und definiert zentrale Fachbegriffe zur besseren Nachvollziehbarkeit.

---

## 🛠️ 1. Warum diese Hardware-Auswahl?

### A. Cisco ISR 4331 (Integrated Services Router)
* **Begründung:** Der ISR 4331 ist ein moderner Branch-Router für mittlere Unternehmen. Er bietet:
  * **Volle IPv6-Unterstützung:** Das Routing von IPv6-Paketen und die Filterung via Access-Lists (ACLs) erfolgt direkt in der Hardware (ASICs), was maximalen Durchsatz garantiert.
  * **Modularen Aufbau:** Er verfügt über integrierte Gigabit-Ethernet-Schnittstellen und serielle Slots (für die WAN-Module).
  * **Investitionsschutz:** Unterstützung von VPN, Quality of Service (QoS) und IPsec, was für spätere Erweiterungen der Standortkopplung wichtig ist.

### B. Cisco Catalyst 3650 (Layer 3 Switch)
* **Begründung:** Der Catalyst 3650 ist ein Enterprise-Switch an der Grenze zwischen Layer 2 und Layer 3 (Multilayer-Switch):
  * **Management & Virtualisierung:** Unterstützt VLANs und 802.1Q-Trunking nach Industriestandard.
  * **Layer-3-Fähigkeiten (SVI):** Erlaubt die Konfiguration von Switched Virtual Interfaces (SVIs) für IPv6. So kann der Switch eine eigene Management-Adresse im VLAN 10 erhalten, über die er per SSH aus anderen Netzen gewartet werden kann.
  * **Power over Ethernet (PoE):** Ermöglicht die spätere direkte Stromversorgung von IP-Telefonen oder Access Points ohne zusätzliche Netzteile.

### C. Serielle Verbindungen (WAN Links)
* **Begründung:** In realen Netzwerken werden Standorte heute meist über Ethernet (MPLS) oder VPN gekoppelt. In Cisco Packet Tracer werden serielle Leitungen verwendet, da sie Punkt-zu-Punkt-Protokolle (wie HDLC oder PPP) nativ abbilden. Dies simuliert eine klassische Standleitung ohne Overhead und erzwingt ein klares Routing-Verhalten im Full-Mesh-Szenario.

---

## ⚙️ 2. Warum diese Mechanismen?

### A. OSPFv3 (Dynamisches Routing) statt statisches Routing
* Statische Routen erfordern bei 4 Routern im Full-Mesh eine hohe Anzahl an manuellen Einträgen. Fällt ein serieller Link aus, bricht die Verbindung ab, da statische Routen nicht reagieren.
* **OSPFv3** ermittelt die Wege automatisch. Fällt z.B. der Link *Hamburg ↔ München* aus, leitet OSPFv3 die Pakete automatisch über *Hamburg ↔ Berlin ↔ München* um (Redundanz/Ausfallsicherheit).

### B. SLAAC mit Stateless DHCPv6
* Unter IPv6 bilden Clients ihre IP-Adresse selbstständig über **SLAAC** (spart Server-Ressourcen und beschleunigt den Netzwerkbeitritt).
* Da Standard-SLAAC (ohne RFC 8106-Erweiterung) jedoch keine DNS-Server-Adressen verteilt, nutzen wir **Stateless DHCPv6**. Der Client baut seine IP via SLAAC, fragt aber den DNS-Server einmalig beim DHCPv6-Server ab. Dies ist der ressourcenschonendste Weg für gemischte Client-Umgebungen.

### C. Stateful DHCPv6 in Hamburg (V10)
* Für den Hauptstandort Hamburg wird testweise Stateful DHCPv6 eingesetzt. Hierbei bestimmt der DHCP-Server die exakte IP-Adresse des Clients (wie bei IPv4). Das ist wichtig für administrative Audits und Compliance: Der Netzwerkadministrator kann im DHCP-Binding-Protokoll exakt nachvollziehen, welcher Client zu welchem Zeitpunkt welche IP-Adresse genutzt hat.

---

## 📖 3. Erklärung wichtiger Fachbegriffe (Glossar)

### Präfixlänge (Prefix Length)
* **Erklärung:** Die Präfixlänge gibt an, wie viele Bits einer IPv6-Adresse für das Netzwerk (Netzwerk-Anteil) reserviert sind. Sie wird mit einem Slash `/` am Ende der Adresse angegeben.
* **Beispiel `/64`:** Eine IPv6-Adresse hat 128 Bit. Bei `/64` sind die ersten 64 Bit das Netz (Präfix) und die hinteren 64 Bit für das Endgerät (Interface ID). Im Gegensatz zu IPv4 entfallen komplizierte Subnetzmasken wie `255.255.255.192`.

### GUA (Global Unicast Address)
* **Erklärung:** Die öffentliche IPv6-Adresse. Jedes Gerät mit einer GUA kann direkt aus dem Internet erreicht werden (sofern keine Firewall/ACL dies blockiert). GUAs beginnen heute meist mit einer `2` oder `3` (z.B. `2001:db8::`).

### ULA (Unique Local Address)
* **Erklärung:** Das IPv6-Gegenstück zu den privaten IPv4-Adressen (z.B. `10.0.0.0/8`). ULAs werden im privaten Firmennetz geroutet, aber im weltweiten Internet blockiert. Sie beginnen mit `fd00::/8`.

### LLA (Link-Local Address)
* **Erklärung:** Eine IPv6-Adresse, die nur im selben physikalischen Netzsegment (Link) gültig ist. Sie beginnt immer mit `fe80::` und wird von Geräten automatisch generiert. Sie wird für die Kommunikation unter Nachbarn (z.B. ARP-Ersatz) und als Ziel für das Standard-Gateway (Next-Hop) verwendet.

### NDP (Neighbor Discovery Protocol)
* **Erklärung:** Ersetzt das veraltete ARP-Protokoll von IPv4. NDP nutzt ICMPv6-Pakete, um:
  * Die MAC-Adresse zu IPv6-Adressen im LAN aufzulösen.
  * Router im Netz zu finden (Router Solicitations / Advertisements).
  * Doppelte IP-Adressen im Netz auszuschließen (Duplicate Address Detection - DAD).

### VLAN (Virtual Local Area Network)
* **Erklärung:** Eine logische Aufteilung eines physischen Switches in mehrere getrennte Netze. Clients in VLAN 10 können ohne Router nicht mit Clients in VLAN 20 kommunizieren, obwohl sie am selben Switch stecken.

### Trunk-Port & 802.1Q
* **Erklärung:** Ein Switchport, über den Datenverkehr für mehrere VLANs gleichzeitig fließen darf (z.B. die Verbindung vom Switch zum Router). Damit der Router weiß, welches Paket in welches VLAN gehört, wird der Standard **IEEE 802.1Q** genutzt, der jedem Paket ein unsichtbares Etikett ("Tag") mit der VLAN-ID anheftet.

### Router-on-a-Stick
* **Erklärung:** Ein Routing-Modell, bei dem ein Router über ein einziges physisches Kabel mit dem Switch verbunden ist. Die Schnittstelle des Routers wird in logische Unter-Schnittstellen (Subinterfaces) aufgeteilt (z.B. `Gi0/0.10` und `Gi0/0.20`), um den getaggten Datenverkehr zwischen den VLANs hin- und herzurouten.
