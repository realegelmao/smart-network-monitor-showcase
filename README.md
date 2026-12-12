# Smart Network Monitor

### Netzwerküberwachung · IT-Automatisierung · Anomalieerkennung

Ein Softwareprojekt für die Überwachung von Netzwerken: Geräte und Dienste im Blick behalten,
Ausfälle erkennen, Konfigurationen sichern und Änderungen nachvollziehen.

[English](README.en.md) · [Demo oder Einsatz anfragen](https://github.com/realegelmao/smart-network-monitor-showcase/issues/new)

**Öffentliche Projektvorstellung. Der Quellcode wird privat verwaltet und ist hier nicht enthalten.**

![Dashboard mit Gerätestatus und Messwerten](screenshots/uebersicht.png)

## Funktionen

| Bereich | Möglichkeiten |
| --- | --- |
| Überwachung | HTTP-, TCP- und SNMP-Prüfungen; Gerätestatus und Messwertverlauf |
| Fehlererkennung | Ausfall- und Wiederherstellungsmeldungen, statistische und ML-basierte Latenzanomalien |
| Automatisierung | Konfigurations-Backups mit Ansible, Versionen und Änderungsvergleich |
| Inventar und Topologie | Geräteverwaltung und interaktive Darstellung der Netzwerkverbindungen |
| Berichte | Verfügbarkeit, SLA-Auswertungen und CSV-Export |
| Zugriffsschutz | HTTPS, Anmeldung, Rate-Limits und CSRF-Schutz; Container ohne Root-Rechte |

## Einblicke

Alle Bilder zeigen **simulierte Geräte und Demo-Daten**. Die Benutzeroberfläche ist auf Deutsch.

### Netzwerkübersicht
![Interaktive Netzwerktopologie](screenshots/topologie.png)

### Verfügbarkeit und SLA
![Verfügbarkeit und SLA-Auswertung](screenshots/sla.png)

### Konfigurations-Backups
![Backups und Konfigurationsvergleich](screenshots/backups.png)

### Geräteverwaltung
![Verwaltung der überwachten Geräte](screenshots/geraete.png)

### Sichtbare Fehlerzustände
![Dashboard mit sichtbarer API-Fehlermeldung](screenshots/api-fehler.png)

## Technologien

Python · FastAPI · Ansible · Docker Compose · Caddy · SQLite · scikit-learn · JavaScript · Chart.js · Cytoscape.js · GitHub Actions

## Verifizierter Stand

Stand **12. Dezember 2026**: Im privaten Quellcode-Repository wurden unter Linux **183 Tests erfolgreich ausgeführt**
(59 Unit-, 100 Integrations- und 24 End-to-End-Tests; keine fehlgeschlagenen oder übersprungenen Tests).
Der Docker-Compose-Build und der anschließende Systemtest bestanden ebenfalls, einschließlich
HTTPS, Anmeldung, Ausfall/Wiederherstellung, Ansible-Backups und Konfigurationsänderungserkennung.

Die Prüfung verwendet simulierte Geräte und lokale Software-Dienste. Echte Switches/Router,
SSH-Backups, große Installationen und Dauerbetrieb sind noch nicht verifiziert.
Derzeit gibt es einen Benutzer ohne Rollen sowie SQLite auf einem einzelnen Server.
Das Projekt eignet sich zur Demonstration und als Grundlage für eine betreute Pilotinstallation;
eine allgemeine Freigabe für kritische Produktionsnetze ist damit nicht verbunden.

## Demo und kommerzieller Einsatz

Interesse an einer Demo, einer Pilotinstallation oder einer Anpassung an eine konkrete Umgebung?
[Hier eine Anfrage stellen](https://github.com/realegelmao/smart-network-monitor-showcase/issues/new).
Umfang, Bereitstellung, Nutzungsrechte, Preis und Support werden individuell vereinbart.
Dieses Repository enthält ausschließlich die Projektvorstellung und Bildschirmaufnahmen, keine installierbare Anwendung.
