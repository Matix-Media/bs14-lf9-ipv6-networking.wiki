# Streamline IPv6 Netzwerk-Migration

Dokumentation zur Standortvernetzung und IPv6-Migration der Streamline GmbH für Baltic Networks (Berufsschule LF9).

---

## Navigation
* [1. Grundlagen](Grundlagen) - Adresstypen, Autokonfiguration & OSPFv3-Theorie
* [2. Konventionen](Konventionen) - Namensgebung, IPAM-Regeln und Passwörter
* [3. Basiskonfiguration](Vorgehen-Basiskonfiguration) - Initiale Einrichtung der Router und Switches
* [4. VLANs & Routing](Vorgehen-VLANs-und-Routing) - VLAN-Setup, Inter-VLAN-Routing & OSPFv3
* [5. DHCPv6 & ACLs](Vorgehen-DHCPv6-und-ACLs) - IP-Adressvergabe und Firewalls/Zugriffslisten
* [6. IPAM & Doku](Dokumentation-und-IPAM) - Komplette Adresstabellen für alle Standorte und WAN-Strecken
* [7. Funktionstests](Funktionstests) - Test-Matrix und CLI-Abnahme
* [8. Designentscheidungen & Glossar](Designentscheidungen-&-Glossar) - Warum wir was so gelöst haben + Begriffserklärungen

---

## Szenario & Topologie

Die Streamline GmbH migriert ihr bisheriges IPv4-Netz vollständig auf natives IPv6. Es gibt 4 Standorte (Hamburg, Lübeck, Berlin, München), die im Full-Mesh über serielle Leitungen vernetzt sind.

| Standort | Router | Switch | VLANs | Geräte |
| :--- | :--- | :--- | :--- | :--- |
| Hamburg (HH) | RT-HH-01 | SW-HH-01 | V10, V20 | 2 Clients |
| Lübeck (HL) | RT-HL-01 | SW-HL-01 | V30, V40 | 2 Clients |
| Berlin (B) | RT-B-01 | SW-B-01 | V50 | DNS + Web-Server |
| München (M) | RT-M-01 | SW-M-01 | V60 | Web-Server |

*Die Router sind im Full-Mesh über serielle WAN-Links verbunden (insgesamt 6 P2P-Strecken).*

---

## MoSCoW Priorisierung

* **Must:** IPAM, Basiskonfiguration, VLANs, statisches Routing, OSPFv3 (PID 42, Area 0), DHCPv6 Stateless, SSH- & HTTP/HTTPS-ACLs, grundlegende Absicherung (Passwörter, Banner, SSH).
* **Should:** DHCPv6 Stateful (Hamburg V10), vollständige IPAM- & Geräte-Konfig-Doku.
* **Could:** DHCPv6 Relay (Doku da PT-Limitation), Hosting der Doku auf dem Web-Server.
* **Won't:** Dual-Stack, NAT/NAT64, IPv4.
