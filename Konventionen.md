# Konventionen

Standards und Absprachen für das Netzwerkprojekt. Die Einhaltung ist zwingend nötig für ein einheitliches Setup und einfaches Troubleshooting.

---

## 1. Namensschema

Geräte und Netze werden nach folgendem Muster benannt:

* **Router:** `RT-[STANDORT]-[NUMMER]` (z.B. `RT-HH-01`, `RT-HL-01`, `RT-B-01`, `RT-M-01`)
* **Switches:** `SW-[STANDORT]-[NUMMER]` (z.B. `SW-HH-01`, `SW-HL-01`, `SW-B-01`, `SW-M-01`)
* **Clients:** `CLI-[STANDORT]-[VLAN]` (z.B. `CLI-HH-V10`)

*Kürzel:* Hamburg = `HH`, Lübeck = `HL`, Berlin = `B`, München = `M`.

---

## 2. IPAM-Vorgaben

Das globale Routing-Präfix der Streamline GmbH ist `2001:db8::/32`.

### Standort-Präfixe (/48)
* **Hamburg (HH):** `2001:db8:1::/48`
* **Lübeck (HL):** `2001:db8:2::/48`
* **Berlin (B):** `2001:db8:3::/48`
* **München (M):** `2001:db8:4::/48`

### VLAN-Subnetze (/64)
Die VLAN-ID wird im 4. Block (Subnetz-ID) kodiert:
* **VLAN 10 (HH-Users-A):** `2001:db8:1:10::/64`
* **VLAN 20 (HH-Users-B):** `2001:db8:1:20::/64`
* **VLAN 30 (HL-Users-A):** `2001:db8:2:30::/64`
* **VLAN 40 (HL-Users-B):** `2001:db8:2:40::/64`
* **VLAN 50 (Berlin-Server):** `2001:db8:3:50::/64`
* **VLAN 60 (München-Server):** `2001:db8:4:60::/64`

### WAN-Transportnetze (ULA)
Punkt-zu-Punkt-Links über serielle Leitungen nutzen den Bereich `fd00::/8`. Jeder Link erhält ein `/64`-Netz:
* **HH ↔ HL Link:** `fd00:0:0:1::/64`
* **HH ↔ B Link:** `fd00:0:0:2::/64`
* **HH ↔ M Link:** `fd00:0:0:3::/64`
* **HL ↔ B Link:** `fd00:0:0:4::/64`
* **HL ↔ M Link:** `fd00:0:0:5::/64`
* **B ↔ M Link:** `fd00:0:0:6::/64`

### IP-Vergabe-Regeln
* **Default Gateways:** Immer die `::1/64` (z.B. `2001:db8:1:10::1`).
* **Switches (Management SVI):** Immer die `::2/64` (z.B. `2001:db8:1:10::2`).
* **Server:** Statisch ab `::10` (z.B. DNS/Webserver Berlin: `2001:db8:3:50::10`).
* **WAN (Seriell):** Der alphabetisch erste Standort erhält die `::1`, der andere die `::2` (z.B. bei HH ↔ HL hat HH die `fd00::1:1` und HL die `fd00::1:2`).

---

## 3. Passwörter & Zugriff

* **Enable Secret:** `Str3amline!` (Verschlüsseltes Passwort für Privilege Mode)
* **Console Line:** `Consol3!` (Konsolenpasswort)
* **SSH-User:** `admin` / `Adm1n!Secure` (Lokaler User für Remote)
* **Domain-Name:** `baltic-networks.de` (Benötigt für RSA-Schlüssel)

### Sicherheitsvorgaben:
1. `service password-encryption` muss überall aktiv sein.
2. Telnet ist deaktiviert, nur SSH erlaubt (`transport input ssh`).
3. Standard-Warnbanner (MOTD) konfigurieren.
