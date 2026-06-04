# Streamline IPv6 – Shared Knowledge Base (Wissensbasis)

Willkommen im Wiki der **Streamline GmbH** zur Standortvernetzung und IPv6-Migration. Diese geteilte Dokumentation dient als zentrale Wissensbasis für B@ltic Networks zur Planung, Konfiguration und Validierung der Netzwerkinfrastruktur.

---

## 📌 Übersicht & Szenario

Die Firma **Streamline** (Streaming-Vermarktung, 120 Mitarbeiter, Hauptsitz Hamburg) betreibt vier Standorte:
* **Hamburg (HH)** – Hauptstandort mit zwei Client-VLANs.
* **Lübeck (HL)** – Zweigstelle mit zwei Client-VLANs.
* **Berlin (B)** – Serverstandort (DNS- und Web-Server).
* **München (M)** – Serverstandort (Web-Server).

Das bisherige IPv4-Netzwerk inklusive Network Address Translation (NAT) wird vollständig auf ein **natives IPv6-Netzwerk** ohne Dual-Stack migriert. Die Simulation erfolgt in **Packet Tracer 9.0**.

### Topologie-Matrix

| Standort | Router-Name | Switch-Name | VLAN-IDs | Angeschlossene Systeme |
| :--- | :--- | :--- | :--- | :--- |
| **Hamburg (HH)** | `RT-HH-01` | `SW-HH-01` | `V10`, `V20` | 2 Client-PCs |
| **Lübeck (HL)** | `RT-HL-01` | `SW-HL-01` | `V30`, `V40` | 2 Client-PCs |
| **Berlin (B)** | `RT-B-01` | `SW-B-01` | `V50` | DNS- + Web-Server |
| **München (M)** | `RT-M-01` | `SW-M-01` | `V60` | Web-Server |

*Die Router sind in einer Full-Mesh-Topologie (vollvermascht) über serielle Leitungen (WAN) miteinander verbunden (insgesamt 6 Links).*

---

## 🗂️ Inhaltsverzeichnis der Wissensbasis

Dieses Wiki ist in logische Kapitel unterteilt, welche Grundlagen, Konventionen und die konkrete technische Umsetzung beschreiben:

1. **[Grundlagen](Grundlagen)**  
   *Theoretische Basics zu IPv6, Adresstypen, Autokonfiguration (SLAAC/DHCPv6) und Routing-Mechanismen.*
2. **[Konventionen](Konventionen)**  
   *Namensschemata, IPAM-Adressbereiche (GUA & ULA), Passwortrichtlinien und standardisierte Konfigurationsvorgaben.*
3. **[Vorgehen: Basiskonfiguration](Vorgehen-Basiskonfiguration)**  
   *Schritt-für-Schritt-Anleitung zur Ersteinrichtung von Hostnamen, Bannern, SSH und IPv6-Aktivierung.*
4. **[Vorgehen: VLANs & Routing](Vorgehen-VLANs-und-Routing)**  
   *Einrichtung von L2/L3-Switches, Router-on-a-Stick, statischem Routing sowie OSPFv3-Konfiguration.*
5. **[Vorgehen: DHCPv6 & ACLs](Vorgehen-DHCPv6-und-ACLs)**  
   *Bereitstellung von IPv6-Adressen via SLAAC/DHCPv6 und Absicherung des Datenverkehrs mittels IPv6-Access-Lists.*
6. **[Dokumentation & IPAM](Dokumentation-und-IPAM)**  
   *Vollständige Adresstabellen für alle Standorte und WAN-Strecken sowie Dokumentationsvorlagen.*
7. **[Funktionstests & Fehlerdiagnose](Funktionstests)**  
   *Test-Matrix zur Abnahme des Projekts und eine Sammlung nützlicher Befehle für das Troubleshooting.*
8. **[Designentscheidungen & Fachbegriffe](Designentscheidungen-&-Glossar)**  
   *Ausführliche Begründung der gewählten Hardware/Mechanismen sowie Definitionen von IPv6-Fachbegriffen.*

---

## 📋 MoSCoW-Priorisierung des Projekts

* **Must-Have (M):** Vollständige IPv6-Adressplanung (IPAM), Basiskonfiguration aller Geräte, VLAN-Einrichtung, statisches Routing, OSPFv3 (Area 0, PID 42), DHCPv6 (SLAAC + DNS), ACLs für SSH- und HTTP/HTTPS-Beschränkungen, grundlegende Geräteabsicherung (Passwörter, Banner, SSH).
* **Should-Have (S):** DHCPv6 Stateful an einem Standort (HH), mindestens eine weitere restriktive ACL-Regel, vollständige IPAM-Tabelle, Konfigurationsdokumentation pro Gerät.
* **Could-Have (C):** Zentraler DHCPv6-Service (mit Relay-Doku), Hosting dieser Dokumentation auf dem simulierten Web-Server in Berlin.
* **Won't-Have (W):** Dual-Stack-Betrieb, NAT/NAT64, jegliche IPv4-Komponenten.
