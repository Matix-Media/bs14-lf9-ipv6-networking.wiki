# Dokumentation & IPAM (IP-Adressen-Management)

Eine sorgfältige IPAM-Dokumentation ist die Grundlage für den stabilen Betrieb und die einfache Wartung des IPv6-Netzwerks der Streamline GmbH.

---

## 🗺️ Vollständiger IPAM-Plan

### 1. Standort-Subnetze (GUA)
Das globale Präfix ist `2001:db8::/32`. Jedes Standort-Subnetz verwendet ein `/48`-Präfix, welches wiederum in `/64`-Subnetze für die jeweiligen VLANs aufgeteilt wird:

| Standort | VLAN | Netz-ID (GUA /64) | Gateway-IP (`::1`) | SVI-IP Switch (`::2`) | Beschreibung / Zuweisung |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **Hamburg (HH)** | `10` | `2001:db8:1:10::/64` | `2001:db8:1:10::1` | `2001:db8:1:10::2` | HH-Users-A (Management & Clients) |
| | `20` | `2001:db8:1:20::/64` | `2001:db8:1:20::1` | – | HH-Users-B (Clients) |
| **Lübeck (HL)** | `30` | `2001:db8:2:30::/64` | `2001:db8:2:30::1` | `2001:db8:2:30::2` | HL-Users-A (Management & Clients) |
| | `40` | `2001:db8:2:40::/64` | `2001:db8:2:40::1` | – | HL-Users-B (Clients) |
| **Berlin (B)** | `50` | `2001:db8:3:50::/64` | `2001:db8:3:50::1` | `2001:db8:3:50::2` | Berlin-Server (Web- & DNS-Server) |
| **München (M)** | `60` | `2001:db8:4:60::/64` | `2001:db8:4:60::1` | `2001:db8:4:60::2` | München-Server (Web-Server) |

---

### 2. WAN-Transportnetze (ULA)
Die Standorte sind vollvermascht über serielle Punkt-zu-Punkt-Links verbunden. Diese nutzen Netze aus dem Unique Local Address (ULA) Bereich `fd00::/8` mit `/64`-Präfixen:

| Link-Bezeichnung | Netz-ID (ULA /64) | Router A (IP / Interface) | Router B (IP / Interface) |
| :--- | :--- | :--- | :--- |
| **Hamburg ↔ Lübeck** | `fd00:0:0:1::/64` | `fd00::1:1` (`Se0/1/0` in HH) | `fd00::1:2` (`Se0/1/0` in HL) |
| **Hamburg ↔ Berlin** | `fd00:0:0:2::/64` | `fd00::2:1` (`Se0/1/1` in HH) | `fd00::2:2` (`Se0/1/0` in B) |
| **Hamburg ↔ München** | `fd00:0:0:3::/64` | `fd00::3:1` (`Se0/2/0` in HH) | `fd00::3:2` (`Se0/1/0` in M) |
| **Lübeck ↔ Berlin** | `fd00:0:0:4::/64` | `fd00::4:1` (`Se0/1/1` in HL) | `fd00::4:2` (`Se0/1/1` in B) |
| **Lübeck ↔ München** | `fd00:0:0:5::/64` | `fd00::5:1` (`Se0/2/0` in HL) | `fd00::5:2` (`Se0/1/1` in M) |
| **Berlin ↔ München** | `fd00:0:0:6::/64` | `fd00::6:1` (`Se0/2/0` in B) | `fd00::6:2` (`Se0/2/0` in M) |

---

### 3. Server IP-Vergabe (Berlin & München)
Die Server erhalten statische IP-Adressen im jeweiligen Standort-Subnetz:
* **DNS + Web-Server (Berlin):** `2001:db8:3:50::10/64`
* **Web-Server (München):** `2001:db8:4:60::10/64`

---

## 📂 Strukturierung der Projektdokumentation (Excel-Vorlage)

Für die fortlaufende Pflege wird empfohlen, das IPAM-Dokument als Tabellenkalkulation (Excel/Calc) mit folgenden Sheets anzulegen:

* **Sheet 1: Standortnetze (LAN):**  
  *Spalten:* Standort, Gerät (Router), Interface, VLAN-ID, IPv6-GUA-Adresse, Netz-Präfix, Typ, Gateway-IP, Beschreibung, Switch-SVI.
* **Sheet 2: WAN-Links:**  
  *Spalten:* Link-Name, ULA-Netz-ID, Router-A Name, Router-A Interface, Router-A IP, Router-B Name, Router-B Interface, Router-B IP.
* **Sheet 3: VLAN-Übersicht:**  
  *Spalten:* VLAN-ID, VLAN-Name, Standort, Netzwerk-ID, IP-Bereich, DHCP-Modus (SLAAC / Stateless / Stateful).
* **Sheet 4: Zugangsdaten & Sicherheit:**  
  *Spalten:* Gerät, Hostname, Typ (Router/Switch), Console-Passwort, Enable Secret, SSH-Username, SSH-Passwort.
* **Sheet 5: Change-Log / Konfigurationsstatus:**  
  *Spalten:* Gerät, Konfigurationsschritt (z.B. OSPF, ACL), Ausgeführt von, Datum, Teststatus (Erfolgreich/Fehlerhaft), Freigabedatum.

---

## 🌐 Could-Have: Doku-Hosting auf dem Berliner Webserver

Um die geteilte Dokumentation auch physisch im Netzwerk verfügbar zu machen, kann die HTML-Variante (`streamline_ipv6_howto.html`) auf dem **Web-Server in Berlin** unter der Adresse `http://[2001:db8:3:50::10]` abgelegt werden. Dadurch können Techniker an jedem Standort (über die funktionierende OSPFv3-Verbindung) direkt aus dem Browser auf das Handbuch zugreifen.
