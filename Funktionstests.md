# Funktionstests & Fehlerdiagnose

Dieses Kapitel beschreibt das Vorgehen zur Überprüfung der Netzwerkfunktionalität sowie nützliche Befehle zur Fehleranalyse (Troubleshooting).

---

## 1. Test-Matrix (Abnahme-Protokoll)

Alle Tests müssen direkt auf den Endgeräten oder Routern in der CLI durchgeführt werden (nicht über das Packet Tracer "Briefumschlag"-Symbol).

| Test-ID | Quelle | Ziel-Adresse / Service | Protokoll / Port | Erwartetes Ergebnis | Status |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **T01** | `RT-HH-01` | `fd00::1:2` (RT-HL-01 WAN) | ICMP (Ping) | 5/5 Pakete erfolgreich empfangen | [ ] |
| **T02** | `RT-HH-01` | `2001:db8:3:50::10` (Webserver Berlin) | ICMP (Ping) | 5/5 Pakete erfolgreich empfangen (OSPFv3 Routing ok) | [ ] |
| **T03** | `CLI-HH-V10` | `2001:db8:1:10::1` (Default Gateway) | ICMP (Ping) | Ping erfolgreich | [ ] |
| **T04** | `CLI-HH-V10` | `2001:db8:1:20::10` (VLAN 20 Client) | ICMP (Ping) | Ping erfolgreich (Inter-VLAN-Routing) | [ ] |
| **T05** | `CLI-HH-V10` | `2001:db8:3:50::10` (Webserver Berlin) | ICMP (Ping) | Ping erfolgreich (End-to-End Routing) | [ ] |
| **T06** | `CLI-HH-V10` | `RT-B-01` (Management-IP) | SSH (Port 22) | Login-Aufforderung erscheint (Zugriff erlaubt) | [ ] |
| **T07** | `CLI-HL-V30` | `RT-B-01` (Management-IP) | SSH (Port 22) | Verbindung wird abgelehnt/Timeout (SSH-ACL sperrt HL) | [ ] |
| **T08** | `CLI-HH-V10` | `[2001:db8:3:50::10]` (Webserver Berlin) | HTTP (Port 80) | Webseite öffnet sich im Webbrowser | [ ] |
| **T09** | `CLI-HL-V30` | `[2001:db8:3:50::10]` (Webserver Berlin) | HTTP (Port 80) | Verbindung abgelehnt (ACL sperrt HTTP für Lübeck) | [ ] |
| **T10** | `CLI-HL-V30` | `[2001:db8:3:50::10]` (Webserver Berlin) | HTTPS (Port 443) | Webseite öffnet sich gesichert | [ ] |
| **T11** | `RT-HH-01` | Nachbarschaften | OSPFv3 | 3 aktive Nachbarn (Full-Mesh) | [ ] |
| **T12** | `CLI-HH-V10` | IP-Vergabe | DHCPv6 / SLAAC | Client erhält GUA-Adresse und DNS-Server-Eintrag | [ ] |

---

## 2. Nützliche CLI-Befehle (Cheat Sheet)

### A. Schnittstellen- und IP-Status
* **Schnelle Übersicht aller IPv6-Interfaces:**
  ```ios
  show ipv6 interface brief
  ```
  *Zeigt IP-Adressen (GUA & Link-Local) sowie den Status (up/up) aller Schnittstellen.*
* **Detaillierte Interface-Informationen:**
  ```ios
  show ipv6 interface GigabitEthernet0/0.10
  ```
  *Wichtig, um zu sehen, ob SLAAC-Meldungen gesendet werden und welche Flags (M/O) aktiv sind.*

### B. Routing-Verifikation
* **Komplette IPv6-Routingtabelle anzeigen:**
  ```ios
  show ipv6 route
  ```
* **Nur statisch konfigurierte Routen anzeigen:**
  ```ios
  show ipv6 route static
  ```
* **Nur über OSPFv3 gelernte Routen anzeigen:**
  ```ios
  show ipv6 route ospf
  ```

### C. OSPFv3-Fehlerdiagnose
* **OSPFv3-Nachbarn auflisten:**
  ```ios
  show ipv6 ospf neighbor
  ```
  *Erwartetes Ergebnis bei funktionstüchtigem WAN: 3 Nachbarn pro Router (im Full-Mesh).*
* **OSPFv3-Datenbank anzeigen:**
  ```ios
  show ipv6 ospf database
  ```

### D. DHCPv6-Überwachung
* **Konfigurierte DHCPv6-Pools anzeigen:**
  ```ios
  show ipv6 dhcp pool
  ```
* **Aktive IPv6-Adressleasen (Bindings) einsehen:**
  ```ios
  show ipv6 dhcp binding
  ```

### E. ACL-Statistik
* **Access-Lists anzeigen und Treffer zählen:**
  ```ios
  show ipv6 access-list
  ```
  *Hilfreich beim Troubleshooting: Zeigt die Anzahl der Pakete ("matches") an, die von den einzelnen Regeln gefiltert wurden.*
