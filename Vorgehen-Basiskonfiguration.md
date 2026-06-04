# Vorgehen: Basiskonfiguration

Dieses Kapitel beschreibt das schrittweise Vorgehen zur Einrichtung der Basiskonfiguration auf allen Routern (Cisco ISR4331) und Switches (Cisco Catalyst 3650).

---

## Schritt 1: Systemidentifikation & Banner einrichten

Melden Sie sich an der CLI des Gerätes an und wechseln Sie in den globalen Konfigurationsmodus. Konfigurieren Sie den Hostnamen gemäß den Namenskonventionen und richten Sie den standardisierten Warnbanner (MOTD) ein.

```ios
enable
configure terminal

! Hostname setzen (Beispiel für Hamburg Router)
hostname RT-HH-01

! Warnbanner konfigurieren
banner motd #
============================================================
  ZUGANG NUR FUER AUTORISIERTE PERSONEN - B@ltic Networks
  Unautorisierter Zugang wird strafrechtlich verfolgt!
============================================================
#
```

---

## Schritt 2: Konsolen- und Privileg-Zugriff absichern

Sichern Sie den direkten Zugang über die Konsole ab und definieren Sie das verschlüsselte Enable-Passwort für den privilegierten Modus. Aktivieren Sie zudem die allgemeine Passwortverschlüsselung.

```ios
! Enable-Passwort verschlüsselt setzen
enable secret Str3amline!

! Konsolenzugang absichern
line console 0
 password Consol3!
 login
 logging synchronous
 exit

! Passwortverschlüsselung im System aktivieren
service password-encryption
```

---

## Schritt 3: SSH für Remote-Administration einrichten

Der SSH-Zugriff muss konfiguriert werden, um Telnet abzulösen. Hierzu muss ein Domain-Name gesetzt sein, um die RSA-Krypto-Schlüssel generieren zu können. Anschließend wird ein lokaler Administrator-Account erstellt.

```ios
! Domain setzen (Voraussetzung für RSA-Key)
ip domain-name baltic-networks.de

! Lokalen Admin-User anlegen
username admin secret Adm1n!Secure

! RSA-Kryptoschlüssel generieren (Modulus: 2048 Bit)
crypto key generate rsa modulus 2048

! SSH-Version 2 erzwingen
ip ssh version 2

! SSH auf den VTY-Lines erzwingen
line vty 0 4
 transport input ssh
 login local
 exit
```

---

## Schritt 4: IPv6-Unicast-Routing aktivieren

Dieser Schritt ist **kritisch**. Ohne diesen Befehl verhalten sich Router und L3-Switches wie IPv6-Hosts und leiten keine IPv6-Pakete zwischen den Schnittstellen weiter.

```ios
! IPv6 Routing global aktivieren
ipv6 unicast-routing
```

---

## Schritt 5: Schnittstellen konfigurieren (WAN-Links)

Konfigurieren Sie die IP-Adressen und Beschreibungen auf den physischen Schnittstellen der WAN-Verbindungen.

```ios
! Beispiel für RT-HH-01 (Verbindungen zu HL, B und M)
interface Serial0/1/0
 description WAN-Link zu RT-HL-01
 ipv6 address fd00::1:1/64
 no shutdown

interface Serial0/1/1
 description WAN-Link zu RT-B-01
 ipv6 address fd00::2:1/64
 no shutdown

interface Serial0/2/0
 description WAN-Link zu RT-M-01
 ipv6 address fd00::3:1/64
 no shutdown

! Physisches LAN-Interface aktivieren
interface GigabitEthernet0/0
 description Trunk-Verbindung zum Switch SW-HH-01
 no shutdown
```

---

## Schritt 6: Switch-spezifische default Route einrichten

Damit die Switches für administrative Zwecke (z.B. SSH) aus anderen Subnetzen erreichbar sind, benötigen sie ein Standard-Gateway. Dies wird im IPv6-Bereich über eine statische Default-Route gelöst.

```ios
! Auf den Switches konfigurieren (Beispiel Hamburg)
ipv6 route ::/0 2001:db8:1:10::1
```
*Hierbei ist `2001:db8:1:10::1` die GUA-IP-Adresse des entsprechenden Router-Subinterfaces (Gateway für das Management-VLAN).*
