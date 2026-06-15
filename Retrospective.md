# Retro / kurze Notizen

Nicht super formal, eher was nach dem Projekt kurz aufgefallen ist.

---

## lief gut

- Kommunikation war meistens gut
  - wenn was nicht ging, haben wir kurz gefragt
  - nicht jeder hat einfach komplett alleine rumprobiert
  - bei Packet Tracer Fehlern kurz zusammen drauf geschaut
- Arbeitsteilung war ok
  - einer mehr IPAM / Adressen
  - einer mehr Router / WAN
  - einer VLANs / Switches
  - einer Tests / Doku
  - am Ende trotzdem nochmal zusammen gecheckt
- IP Plan war hilfreich
  - ohne Tabelle wäre es komplett unübersichtlich geworden
  - VLAN Nummern in der IPv6 Adresse waren praktisch
- Doku nebenbei gemacht
  - nicht alles erst ganz am Schluss
  - Commands teilweise direkt kopiert
- Tests haben geholfen
  - ping
  - show ipv6 route
  - show ipv6 ospf neighbor
  - DHCPv6 check
  - ACL check

---

## war nervig / ging nicht so gut

- manche Fehler waren schwer zu finden, weil Packet Tracer nicht immer klar sagt was falsch ist
- OSPFv3 ging erst nicht direkt, weil man schnell kleine Sachen vergisst
  - router-id
  - process id
  - interface aktivieren
- ACLs haben mehr Zeit gebraucht als gedacht
  - vor allem testen ob wirklich nur das erlaubt ist was erlaubt sein soll
- DHCPv6 war etwas verwirrend mit SLAAC / stateless / stateful
- manche Notizen waren nur im Chat / mündlich und nicht direkt im Wiki
- am Ende war bisschen Zeitdruck

---

## gelernt

- erst IPAM fertig machen, dann konfigurieren
- kleine Schritte testen, nicht alles auf einmal ändern
- bei IPv6 genau auf Prefix und Interface achten
- OSPFv3 lieber direkt mit `show` Befehlen prüfen
- ACLs brauchen klare Testfälle
- Doku ist einfacher, wenn man sie direkt beim Arbeiten schreibt

---

## nächstes mal anders

- direkt am Anfang eine Testliste machen
- nach jedem großen Schritt kurz Wiki aktualisieren
- mehr Screenshots / Commands sammeln
- finale Tests nicht erst ganz am Ende
- bei Fehlern kurz aufschreiben was es war und wie es gefixt wurde
