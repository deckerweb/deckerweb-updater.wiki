# Changelog

[English](Changelog)

Der Updater wurde zuvor bereits als V1 und V2 in deckerweb-Plugins eingesetzt. Die eigenständige Release-Historie in diesem Repository beginnt mit Version 2.1.0.

### 2.4.0 · 2026-11-08

- **Verbessert:** Installierte Plugins erhalten normale WordPress-Updates unabhängig von Katalogeinstellung, Katalogversion und Katalogverfügbarkeit der Library.

- **Verbessert:** Reproduzierbare WordPress-Sicherheitsprüfungen und native Updatetests mit einem CI-Workflow.

- **Behoben:** Private Downloads begrenzen jetzt Größe und Gesamtdauer, einschließlich Weiterleitungen und abgebrochener Übertragungen.

- **Behoben:** Updatepakete müssen vor dem Ersetzen zur Pluginidentität, angebotenen Version und tatsächlichen Plattformanforderungen passen.

- **Behoben:** Abgelehnte Katalogpakete werden vom Eigentümer bereinigt, ohne fremde Dateien zu löschen.

### 2.3.0 · 2026-11-02

- **Neu:** Sichere optionale Katalogdiagnosen erklären die fehlgeschlagene Update-Stufe in der Sprache des Hosts.

- **Verbessert:** Normalisierte Katalog-ZIPs werden ohne weiteren Download mit allen installierbaren Inhalten des unabhängig geprüften Originals verglichen.

- **Behoben:** Von der Library normalisierte Pakete scheitern nicht mehr allein an anderen Archivbytes durch Kompression oder Metadaten.

- **Sonstiges:** Einbindungsbeispiele und zweisprachige Dokumentation erläutern Paketintegrität, sichere Diagnosen und ältere Library-Versionen. PHP 8.1 und hostabhängige WordPress-Anforderungen bleiben unverändert.

### 2.2.1 · 2026-10-21

- **Behoben:** Aktualisierte Host-Einbindungen verwenden ihren festgelegten Updater auch dann, wenn ein anderes Plugin bereits eine ältere V2-Implementierung geladen hat.

- **Verbessert:** Release-Metadatencaches sind nach Implementierungsversion, Repository und öffentlichem beziehungsweise privatem Modus getrennt.

### 2.2.0 · 2026-10-21

- **Neu:** Optionale öffentliche Kataloganbieter prüfen die aktuelle Release-Freigabe und die Prüfsumme des heruntergeladenen Pakets.

- **Verbessert:** Ein gemeinsamer, ausblendbarer Admin-Hinweis hilft bei möglichen Konflikten mit aktivem Git Updater.

- **Behoben:** Konfigurationsfehler werden maskiert ausgegeben, ungültige Updatekontexte ignoriert und öffentliche Paket-URLs strenger geprüft.

- **Sonstiges:** Ergänzte interne API-Dokumentation und Übersetzungsvorlagen für Host-Plugins.

### 2.1.0 · 2026-10-06

- **Neu:** Private GitHub-Updates über einen repositorygebundenen Authentifizierungsanbieter.

- **Neu:** Updater-Meldungen verwenden die bestehende Host-Textdomain, einschließlich deutscher Du-/Sie-Kataloge.

- **Verbessert:** Authentifizierte Release-Assets und Source-Archive nutzen denselben nativen WordPress-Updateablauf.

- **Verbessert:** Tokenrotation unterstützt die ausdrückliche Invalidierung des Metadatencaches.

- **Behoben:** Private Downloads und Archivnormalisierung berücksichtigen den Core-Bulk-Kontext je Paket.

- **Sonstiges:** Bestehende Public-Aufrufe, lokale Grafiken und Releaseinformationen bleiben erhalten.
