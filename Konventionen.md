# Konventionen (IPAM & Standards)

Dieses Kapitel beschreibt die vereinbarten Konventionen und Standards für das Netzwerkprojekt. Die Einhaltung dieser Vorgaben ist zwingend erforderlich, um Konsistenz beim Aufbau und beim Troubleshooting zu gewährleisten.

---

## 1. Namenskonventionen (Naming Conventions)

Alle Geräte im Netzwerk erhalten einen eindeutigen Hostnamen, der Standort und Funktion beschreibt:

| Gerätetyp | Namensschema | Beispiele |
| :--- | :--- | :--- |
| **Router** | `RT-[STANDORT]-[NUMMER]` | `RT-HH-01`, `RT-HL-01`, `RT-B-01`, `RT-M-01` |
| **Switches** | `SW-[STANDORT]-[NUMMER]` | `SW-HH-01`, `SW-HL-01`, `SW-B-01`, `SW-M-01` |
| **Clients** | `CLI-[STANDORT]-[VLAN]` | `CLI-HH-V10`, `CLI-HL-V30` |

*Standort-Kürzel:* Hamburg = `HH` · Lübeck = `HL` · Berlin = `B` · München = `M`

---

## 2. IPv6-Adressplanung (IPAM)

Das globale Routing-Präfix der Streamline GmbH ist `2001:db8::/32` (für Simulationen reservierter Bereich).

### A. Aufteilung der Standort-Präfixe (/48)
Jedem Standort wird ein `/48`-Subnetz aus dem globalen Präfix zugewiesen:
* **Hamburg (HH):** `2001:db8:1::/48`
* **Lübeck (HL):** `2001:db8:2::/48`
* **Berlin (B):** `2001:db8:3::/48`
* **München (M):** `2001:db8:4::/48`

### B. VLAN-Subnetzaufteilung (/64)
Innerhalb des Standorts wird für jedes VLAN ein `/64`-Subnetz gebildet. Die VLAN-ID wird direkt im 4. Block (Subnetz-ID) kodiert:
* **VLAN 10 (HH-Users-A):** `2001:db8:1:10::/64`
* **VLAN 20 (HH-Users-B):** `2001:db8:1:20::/64`
* **VLAN 30 (HL-Users-A):** `2001:db8:2:30::/64`
* **VLAN 40 (HL-Users-B):** `2001:db8:2:40::/64`
* **VLAN 50 (Berlin-Server):** `2001:db8:3:50::/64`
* **VLAN 60 (München-Server):** `2001:db8:4:60::/64`

### C. WAN-Transportnetze (ULA)
Die Punkt-zu-Punkt-Links (Serielle Verbindungen) nutzen Adressen aus dem Unique Local Address (ULA) Bereich `fd00::/8`. Jeder serielle Link erhält ein `/64`-Netz:
* **HH ↔ HL Link:** `fd00:0:0:1::/64`
* **HH ↔ B Link:** `fd00:0:0:2::/64`
* **HH ↔ M Link:** `fd00:0:0:3::/64`
* **HL ↔ B Link:** `fd00:0:0:4::/64`
* **HL ↔ M Link:** `fd00:0:0:5::/64`
* **B ↔ M Link:** `fd00:0:0:6::/64`

### D. Adressvergabe-Regeln innerhalb eines Subnetzes
* **Default Gateways (Router-Subinterfaces):** Immer die erste nutzbare IP des Subnetzes, z.B. `::1/64` (z.B. `2001:db8:1:10::1`).
* **Switches (Management SVIs):** Immer die zweite IP des Subnetzes, z.B. `::2/64` (z.B. `2001:db8:1:10::2`).
* **Statische Server / Drucker:** Beginnend ab `::10` (z.B. DNS+Webserver Berlin: `2001:db8:3:50::10`).
* **WAN-Schnittstellen (Seriell):** Der Router mit dem alphabetisch kleineren Standort-Kürzel erhält die `::1`, der andere die `::2` (Beispiel HH ↔ HL: RT-HH-01 hat `fd00::1:1`, RT-HL-01 hat `fd00::1:2`).

---

## 3. Zugangsdaten & Sicherheitskonventionen

Um unbefugten Zugriff in der Simulation und im späteren Betrieb zu verhindern, gelten folgende Passwortkonventionen:

| Zweck | Zugangsdaten / Passwort | Beschreibung |
| :--- | :--- | :--- |
| **Enable Secret** | `Str3amline!` | Passwort für den privilegierten Modus (verschlüsselt) |
| **Console Line** | `Consol3!` | Absicherung des direkten Konsolenkabels |
| **SSH-Benutzer** | `admin` / `Adm1n!Secure` | Lokales Benutzerkonto für den Remote-Zugriff |
| **Domain-Name** | `baltic-networks.de` | Notwendig zur Generierung des Krypto-Schlüssels |

### Zusätzliche Sicherheitsvorgaben:
1. **Passwort-Verschlüsselung:** Auf jedem Cisco-Gerät muss `service password-encryption` aktiv sein, um Klartextpasswörter in der Konfigurationsdatei unkenntlich zu machen.
2. **SSH-Erzwingung:** Telnet ist verboten. Auf VTY-Lines ist ausschließlich `transport input ssh` zu konfigurieren.
3. **Banner-Meldung (MOTD):** Jedes Gerät muss eine standardisierte Login-Warnmeldung anzeigen.
