# Basiskonfiguration

Konfigurationsschritte für alle Router (Cisco ISR4331) und Switches (Cisco Catalyst 3650).

---

## 1. Hostname & Banner

```ios
enable
configure terminal

! Hostname setzen (Beispiel Hamburg)
hostname RT-HH-01

! Login-Warnung einrichten
banner motd #
============================================================
  ZUGANG NUR FUER AUTORISIERTE PERSONEN - B@ltic Networks
  Unautorisierter Zugang wird strafrechtlich verfolgt!
============================================================
#
```

---

## 2. Passwörter & lokale Sicherheit

```ios
! Enable-Passwort setzen (verschlüsselt)
enable secret Str3amline!

! Konsolenzugriff absichern
line console 0
 password Consol3!
 login
 logging synchronous
 exit

! Passwortverschlüsselung aktivieren
service password-encryption
```

---

## 3. SSH einrichten

```ios
! Domain setzen (nötig für RSA)
ip domain-name baltic-networks.de

! Lokaler Admin-User
username admin secret Adm1n!Secure

! RSA-Key generieren
crypto key generate rsa modulus 2048

! SSH v2 erzwingen und Telnet abschalten
ip ssh version 2
line vty 0 4
 transport input ssh
 login local
 exit
```

---

## 4. IPv6-Routing aktivieren

Dieser Befehl muss zwingend auf jedem Router und Layer-3-Switch konfiguriert werden, da sonst keine IPv6-Pakete weitergeleitet werden.

```ios
ipv6 unicast-routing
```

---

## 5. Interface-Konfiguration (WAN-Links)

Beispielhafte Konfiguration der seriellen Verbindungen und des LAN-Interfaces auf `RT-HH-01`:

```ios
! Serielles Interface zu RT-HL-01
interface Serial0/1/0
 description WAN-Link zu RT-HL-01
 ipv6 address fd00::1:1/64
 no shutdown

! Serielles Interface zu RT-B-01
interface Serial0/1/1
 description WAN-Link zu RT-B-01
 ipv6 address fd00::2:1/64
 no shutdown

! Serielles Interface zu RT-M-01
interface Serial0/2/0
 description WAN-Link zu RT-M-01
 ipv6 address fd00::3:1/64
 no shutdown

! LAN-Interface zum Switch
interface GigabitEthernet0/0
 description Trunk-Verbindung zum Switch SW-HH-01
 no shutdown
```

---

## 6. Switch-spezifisch: Default Route

Damit die Switches aus anderen Netzen über SSH erreichbar sind, benötigen sie eine Default Route zum lokalen Router-Subinterface:

```ios
! Auf den Switches konfigurieren (Beispiel Hamburg)
ipv6 route ::/0 2001:db8:1:10::1
```
