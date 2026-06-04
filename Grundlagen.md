# Grundlagen (IPv6-Grundwissen)

Dieses Kapitel fasst das theoretische Fundament zusammen, welches für das Verständnis der IPv6-Migration und der gewählten Konfigurationen notwendig ist.

---

## 1. IPv6-Adresstypen

Im Gegensatz zu IPv4 werden bei IPv6 Adressen standardmäßig in Hexadezimalnotation geschrieben und sind 128 Bit lang. Für dieses Projekt werden drei spezifische Adresstypen verwendet:

### A. Global Unicast Addresses (GUA)
* **Bereich:** `2000::/3` (für dieses Projekt simuliert aus `2001:db8::/32`)
* **Bedeutung:** Entspricht den öffentlichen IPv4-Adressen. Sie sind weltweit eindeutig und im Internet routingfähig.
* **Struktur:** Besteht aus dem globalen Routing-Präfix, der Subnetz-ID und der Interface-ID (Host-Anteil, typischerweise 64 Bit).

### B. Unique Local Addresses (ULA)
* **Bereich:** `fc00::/7` (praktisch meist `fd00::/8`)
* **Bedeutung:** Entspricht den privaten IPv4-Adressbereichen (z.B. `10.0.0.0/8`). Sie werden innerhalb einer Organisation geroutet, aber niemals im globalen Internet.
* **Einsatz im Projekt:** Verbindung der Standorte über die Punkt-zu-Punkt-WAN-Strecken (serielle Leitungen).

### C. Link-Local Addresses (LLA)
* **Bereich:** `fe80::/10`
* **Bedeutung:** Jedes IPv6-aktivierte Interface generiert automatisch eine Link-Local-Adresse. Sie ist nur im selben Layer-2-Segment (Link) gültig und wird nicht über Router hinweg weitergeleitet.
* **Funktion:** Unabdingbar für das Neighbor Discovery Protocol (NDP) und als Next-Hop-Adresse für Routing-Protokolle (z.B. OSPFv3).

---

## 2. IPv6-Autokonfiguration (DHCPv6 vs. SLAAC)

Für die Zuweisung von IPv6-Adressen an Clients gibt es verschiedene Mechanismen, die über Flags in den Router Advertisements (RA) gesteuert werden:

```
                  +--------------------------------+
                  | Router Advertisement (RA)      |
                  +--------------------------------+
                                  |
            +---------------------+---------------------+
            |                                           |
    [M=0, O=0]                                  [O=1 oder M=1]
            |                                           |
            v                                           v
     Nur SLAAC (Standard)                      Zusatzdienste aktiv
  (Adresse & Gateway autonom)                           |
                                          +-------------+-------------+
                                          |                           |
                                      [M=0, O=1]                  [M=1, O=*]
                                          |                           |
                                          v                           v
                                     Stateless DHCP              Stateful DHCP
                                 (SLAAC + DNS via DHCP)     (Adresse + DNS via DHCP)
```

* **SLAAC (Stateless Address Autoconfiguration):**
  * Der Client lauscht auf Router Advertisements, nimmt das `/64`-Präfix und generiert die Interface-ID selbst (entweder per EUI-64 aus der MAC-Adresse oder über temporäre Zufalls-IDs).
  * **Vorteil:** Kein DHCP-Server nötig, sehr ausfallsicher.
* **Stateless DHCPv6 (SLAAC + DHCPv6-Server):**
  * Der Client bezieht seine Adresse und sein Standard-Gateway per SLAAC, holt sich aber zusätzliche Informationen (wie DNS-Server-IPs oder Domain-Namen) von einem DHCPv6-Server.
  * **Steuerung:** `other-config-flag` (O-Flag) = 1, `managed-config-flag` (M-Flag) = 0.
* **Stateful DHCPv6:**
  * Der Client bezieht sowohl seine IPv6-Adresse als auch DNS-Informationen vollständig vom DHCPv6-Server. Der Router vergibt in diesem Szenario per RA nur das Standard-Gateway.
  * **Steuerung:** `managed-config-flag` (M-Flag) = 1.

---

## 3. Dynamic Routing mit OSPFv3

OSPFv3 (Open Shortest Path First Version 3) ist das Standard-Routing-Protokoll für IPv6. Wichtige Unterschiede zu OSPFv2 (IPv4):
* **Prozessierung per Link:** OSPFv3 läuft auf Basis von Links (Subnetzen), nicht auf Basis von IPv6-Netzwerkpräfixen. Router im gleichen Link können Nachbarn werden, selbst wenn sie unterschiedliche IPv6-Subnetze verwenden.
* **Link-Local Next Hop:** IPv6 verwendet Link-Local-Adressen (`fe80::`) als Next-Hop-Adressen für den OSPFv3-Nachbarschaftsaufbau und die Routen-Eintragung.
* **Router-ID:** Da IPv6-Adressen 128 Bit groß sind, verwendet OSPFv3 weiterhin eine **32-Bit-Router-ID** in IPv4-Schreibweise (z.B. `1.1.1.1`). Diese muss manuell konfiguriert werden, da ohne IPv4-Adressen auf den Geräten keine automatische ID ermittelt werden kann.

---

## 4. IPv6 Access Control Lists (ACLs)

IPv6-Access-Lists filtern den Datenverkehr basierend auf IP-Adressen, Ports und Protokollen. Wichtige Besonderheiten:
* **Implizite Permits:** Am Ende jeder IPv6-ACL stehen implizite Freigaben für Neighbor Discovery (ND) Pakete (`permit icmp any any nd-na` und `permit icmp any any nd-ns`). Dadurch wird verhindert, dass eine ACL versehentlich die grundlegende IPv6-Kommunikation (Adressauflösung) blockiert.
* **Implizites Deny:** Nach den impliziten ND-Freigaben folgt – wie bei IPv4 – ein implizites `deny ipv6 any any`. Daher muss am Ende einer erlaubenden ACL ein explizites `permit ipv6 any any` stehen.
* **Platzierung:** IPv6-ACLs werden mit dem Befehl `ipv6 traffic-filter [ACL-NAME] [in|out]` auf Schnittstellen angewendet.
