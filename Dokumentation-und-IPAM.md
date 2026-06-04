# Dokumentation & IPAM

Übersicht aller Subnetze, Transportnetze und Adresszuweisungen.

---

## 1. Subnetzplanung (Global Unicast - GUA)

Als Basis dient das Präfix `2001:db8::/32`. Die Subnetze werden pro Standort als `/48` und pro VLAN als `/64` vergeben:

| Standort | VLAN | Netz-ID (GUA /64) | Gateway-IP (`::1`) | Management Switch (`::2`) | Beschreibung |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **Hamburg (HH)** | `10` | `2001:db8:1:10::/64` | `2001:db8:1:10::1` | `2001:db8:1:10::2` | HH-Users-A & Management |
| | `20` | `2001:db8:1:20::/64` | `2001:db8:1:20::1` | – | HH-Users-B |
| **Lübeck (HL)** | `30` | `2001:db8:2:30::/64` | `2001:db8:2:30::1` | `2001:db8:2:30::2` | HL-Users-A & Management |
| | `40` | `2001:db8:2:40::/64` | `2001:db8:2:40::1` | – | HL-Users-B |
| **Berlin (B)** | `50` | `2001:db8:3:50::/64` | `2001:db8:3:50::1` | `2001:db8:3:50::2` | Servernetz (Web + DNS) |
| **München (M)** | `60` | `2001:db8:4:60::/64` | `2001:db8:4:60::1` | `2001:db8:4:60::2` | Servernetz (Web) |

---

## 2. Transportnetze (Unique Local - ULA)

Die WAN-Punkt-zu-Punkt-Verbindungen nutzen das ULA-Präfix `fd00::/8` mit jeweils einem `/64` pro Link:

| Link | Netz-ID (ULA /64) | IP Router A (Interface) | IP Router B (Interface) |
| :--- | :--- | :--- | :--- |
| **HH ↔ HL** | `fd00:0:0:1::/64` | `fd00::1:1` (`Se0/1/0` HH) | `fd00::1:2` (`Se0/1/0` HL) |
| **HH ↔ B** | `fd00:0:0:2::/64` | `fd00::2:1` (`Se0/1/1` HH) | `fd00::2:2` (`Se0/1/0` B) |
| **HH ↔ M** | `fd00:0:0:3::/64` | `fd00::3:1` (`Se0/2/0` HH) | `fd00::3:2` (`Se0/1/0` M) |
| **HL ↔ B** | `fd00:0:0:4::/64` | `fd00::4:1` (`Se0/1/1` HL) | `fd00::4:2` (`Se0/1/1` B) |
| **HL ↔ M** | `fd00:0:0:5::/64` | `fd00::5:1` (`Se0/2/0` HL) | `fd00::5:2` (`Se0/1/1` M) |
| **B ↔ M** | `fd00:0:0:6::/64` | `fd00::6:1` (`Se0/2/0` B) | `fd00::6:2` (`Se0/2/0` M) |

---

## 3. Server-IPs

Die Server sind statisch konfiguriert:
* **DNS + Webserver (Berlin):** `2001:db8:3:50::10/64`
* **Webserver (München):** `2001:db8:4:60::10/64`

---

## 4. Strukturierung der Excel-IPAM (Dokumentationsvorlage)

Zur Dokumentation in Excel wird folgende Tabellenstruktur empfohlen:

* **Tabelle 1: Standortnetze (LAN):**  
  Spalten: Standort, Gerät, Interface, VLAN-ID, IPv6-GUA-Adresse, Präfix, Typ, Gateway-IP, Beschreibung.
* **Tabelle 2: WAN-Strecken:**  
  Spalten: Link-Name, ULA-Netz-ID, Router A, Interface A, IP A, Router B, Interface B, IP B.
* **Tabelle 3: VLANs:**  
  Spalten: VLAN-ID, Name, Standort, Netz-ID, Gateway, DHCP-Modus.
* **Tabelle 4: Zugangsdaten:**  
  Spalten: Gerät, Hostname, Typ, Console-Passwort, Enable Secret, SSH-User, SSH-Passwort.
* **Tabelle 5: Change-Log:**  
  Spalten: Datum, Gerät, Änderung, Ausgeführt von, Test-Status.
