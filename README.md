# Solar, Home Assistant, Modbus & KOReader

Hier findest du meine Open-Source-Projekte rund um lokale Energieintegration, Batteriespeicher, Visualisierung in Home Assistant, Modbus-Gateways und E-Books mit KOReader.

Die Projekte sind unabhängig voneinander nutzbar. Sie werden nicht von den jeweiligen Geräteherstellern unterstützt und beruhen teils auf lokalen Protokollen und praktischen Beobachtungen. Bitte lies vor Änderungen an Energieanlagen immer die Hinweise im jeweiligen Projekt.

## Projekte

| Projekt | Wofür ist es gedacht? | Geeignet für |
|---|---|---|
| [Envertech Local](https://github.com/SyntaxSorcerer7/envertech-local) | Lokale Home-Assistant-Integration für Envertech-µ-Wechselrichter – ohne Cloud. | Nutzer:innen von Envertech EVT-Mikrowechselrichtern und Home Assistant |
| [Solar Flow Card](https://github.com/SyntaxSorcerer7/home-assistant-solar-flow-card) | HACS-kompatible Dashboard-Karte für PV-, Batterie-, Haus- und Netzenergieflüsse. | Home-Assistant-Dashboards und Energievisualisierung |
| [MARSTEK B2500 MQTT tools](https://github.com/SyntaxSorcerer7/marstek-b2500-mqtt-tools) | Lokale MQTT-Werkzeuge und dokumentierte Erkenntnisse für B2500 V2 / HMJ-2. | Fortgeschrittene Nutzer:innen mit eigenem MQTT-Broker |
| [ESP32 Modbus RTU/TCP Gateway](https://github.com/SyntaxSorcerer7/modbus-gateway) | ESP32-Firmware, die Modbus-RTU-Geräte über RS485 mit Modbus-TCP-Clients verbindet. | Nutzer:innen von Modbus-RTU-Geräten und ESP32-Boards |
| [ABB B23 Modbus-TCP-Simulator](https://github.com/SyntaxSorcerer7/modbus) | Simuliert ABB-B23-Messwerte über Modbus TCP; ein Python-Client liest sie aus. | Tests und Entwicklung ohne physischen Stromzähler |
| [Shelfmark für KOReader](https://github.com/SyntaxSorcerer7/shelfmark.koplugin) | Shelfmark direkt im E-Reader durchsuchen, Buchabrufe auf dem Server starten und die Abrufliste offline ansehen. | KOReader-Nutzer:innen mit eigenem Shelfmark-Server und optional OPDS Plus |

## Wo anfangen?

- Du möchtest deinen **Envertech-Wechselrichter lokal in Home Assistant einbinden**? Starte mit [Envertech Local](https://github.com/SyntaxSorcerer7/envertech-local).
- Du möchtest **PV, Speicher, Hausverbrauch und Netzfluss übersichtlich darstellen**? Nutze die [Solar Flow Card](https://github.com/SyntaxSorcerer7/home-assistant-solar-flow-card).
- Du verwendest einen **MARSTEK B2500 V2 / HMJ-2** und möchtest Status oder MQTT-Konfiguration lokal prüfen? Sieh dir die [B2500 MQTT tools](https://github.com/SyntaxSorcerer7/marstek-b2500-mqtt-tools) an.

- Du möchtest **ein Modbus-RTU-Gerät über TCP erreichen**? Nutze das [ESP32 Modbus RTU/TCP Gateway](https://github.com/SyntaxSorcerer7/modbus-gateway).
- Du möchtest **Modbus-Abfragen ohne physischen ABB-B23-Zähler testen**? Starte den [ABB B23 Modbus-TCP-Simulator](https://github.com/SyntaxSorcerer7/modbus).
- Du möchtest **Shelfmark direkt auf deinem E-Reader nutzen**? Mit [Shelfmark für KOReader](https://github.com/SyntaxSorcerer7/shelfmark.koplugin) kannst du nach Titel oder Autor suchen, eine aktive Suchbibliothek wählen und Bücher über deinen Server abrufen.

## Mitwirken

Fehlerberichte und Pull Requests sind willkommen. Bitte füge eine anonymisierte Beschreibung der Umgebung, die verwendete Software-/Firmware-Version und nachvollziehbare Schritte zum Reproduzieren bei.
