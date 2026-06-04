# Funktionstests

Prüfmatrix zur Abnahme der Funktionalität und Befehle zur Fehlersuche.

---

## 1. Test-Matrix

*Hinweis: Alle Tests sind direkt auf den Endgeräten oder Routern in der CLI auszuführen. Der Packet Tracer-Umschlag (grafischer Ping) soll vermieden werden.*

| Test-ID | Von | Zu / Service | Protokoll / Port | Erwartetes Ergebnis | Status |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **T01** | `RT-HH-01` | `fd00::1:2` (RT-HL-01 WAN) | ICMP (Ping) | Ping erfolgreich (WAN-Verbindung ok) | [ ] |
| **T02** | `RT-HH-01` | `2001:db8:3:50::10` (Webserver Berlin) | ICMP (Ping) | Ping erfolgreich (Routing über OSPFv3) | [ ] |
| **T03** | `CLI-HH-V10` | `2001:db8:1:10::1` (Default Gateway) | ICMP (Ping) | Ping erfolgreich (Gateway-Erreichbarkeit) | [ ] |
| **T04** | `CLI-HH-V10` | `2001:db8:1:20::10` (VLAN 20 Client) | ICMP (Ping) | Ping erfolgreich (Inter-VLAN-Routing) | [ ] |
| **T05** | `CLI-HH-V10` | `2001:db8:3:50::10` (Webserver Berlin) | ICMP (Ping) | Ping erfolgreich (End-to-End-Konnektivität) | [ ] |
| **T06** | `CLI-HH-V10` | `RT-B-01` | SSH (Port 22) | Login-Eingabe möglich (Erlaubter Zugriff) | [ ] |
| **T07** | `CLI-HL-V30` | `RT-B-01` | SSH (Port 22) | Connection refused / Timeout (ACL blockt Zugriff) | [ ] |
| **T08** | `CLI-HH-V10` | `[2001:db8:3:50::10]` (Webserver Berlin) | HTTP (Port 80) | Webseite lädt | [ ] |
| **T09** | `CLI-HL-V30` | `[2001:db8:3:50::10]` (Webserver Berlin) | HTTP (Port 80) | Verbindung abgelehnt (ACL blockt Port 80) | [ ] |
| **T10** | `CLI-HL-V30` | `[2001:db8:3:50::10]` (Webserver Berlin) | HTTPS (Port 443) | Webseite lädt verschlüsselt | [ ] |
| **T11** | `RT-HH-01` | Nachbarn | OSPFv3 | 3 aktive OSPF-Nachbarn vorhanden | [ ] |
| **T12** | `CLI-HH-V10` | Interface-Status | DHCPv6 / SLAAC | IP erhalten & korrekter DNS-Server zugewiesen | [ ] |

---

## 2. Nützliche Befehle (Cheat Sheet)

### Interface- und IP-Status
* **Schnittstellen und IPs auf einen Blick:**
  ```ios
  show ipv6 interface brief
  ```
* **Ausführliche Interface-Informationen (z.B. für Router Advertisements):**
  ```ios
  show ipv6 interface GigabitEthernet0/0.10
  ```

### Routing-Verifikation
* **Komplette IPv6-Routing-Tabelle:**
  ```ios
  show ipv6 route
  ```
* **Nur statische Einträge:**
  ```ios
  show ipv6 route static
  ```
* **Nur OSPFv3-Routen:**
  ```ios
  show ipv6 route ospf
  ```

### OSPFv3-Kontrolle
* **Aktive OSPFv3-Nachbarn:**
  ```ios
  show ipv6 ospf neighbor
  ```
* **OSPFv3 Link-State-Datenbank:**
  ```ios
  show ipv6 ospf database
  ```

### DHCPv6-Prüfung
* **Angelegte Pools:**
  ```ios
  show ipv6 dhcp pool
  ```
* **Aktuell vergebene IP-Adressen (Bindings):**
  ```ios
  show ipv6 dhcp binding
  ```

### ACLs prüfen
* **Filterregeln und Hitcount (Matches):**
  ```ios
  show ipv6 access-list
  ```
