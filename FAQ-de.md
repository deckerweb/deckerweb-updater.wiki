# Fragen nach Themen

[English](FAQ)

## Einstieg

### Installiere ich ein eigenes Updater-Plugin?

Nein. Der Host bindet einen festen Versionsstand ein. Nutze die üblichen Installations- und Updateschritte des Host-Plugins.

### Brauchen öffentliche Updates einen GitHub-Token?

Nein. Öffentliche Repositories bleiben ohne Authentifizierung. Nur entsprechend konfigurierte private Repositories benötigen Zugangsdaten.

## Updates

### Kann ich Updates aus einem privaten Repository erhalten?

Ja. Der Host muss den Private-Modus aktivieren und einen repositorygebundenen Provider bereitstellen. Ein Fine-grained PAT mit Contents read und Metadata read unterstützt die geprüften Release- und Archivendpunkte.

### Schaltet der Updater automatische Updates ein?

Nein. Er unterstützt die normale WordPress-Update-Engine. Die Einstellung für automatische Updates bleibt bei WordPress und dem Host.

## Einbindung

### Können mehrere Plugins V2 einbinden?

Ja. Ab 2.2.1 verwenden aktualisierte Adapter die Klasse, die ihre eingebettete Runtime zurückgibt. Das funktioniert auch dann, wenn ein anderes Plugin zuvor eine ältere V2-Klasse geladen hat. Alte Adapter müssen auf diese Einbindung umgestellt werden; nur die PHP-Datei zu ersetzen genügt nicht. Die genauen Schritte stehen in der Einbindungsanleitung.

## Lokalisierung

### Gibt es eine zusätzliche Textdomain?

Nein. Updater-Strings werden in die Hostkataloge übernommen und über einen Hostcallback übersetzt.

## Sicherheit

### Was passiert nach einem Tokenwiderruf?

Private Downloads werden auch bei noch gecachten Metadaten abgelehnt. Ein abgelehnter Download ersetzt das installierte Plugin nicht; das Aktivierungsverhalten verantwortet der aufrufende Hostablauf.

## Updates

### Wann werden Metadaten aktualisiert?

Erfolgreiche Metadaten werden 30 Minuten, Fehlschläge 10 Minuten gespeichert. WordPress plant die Prüfungen; manuelles Aktualisieren und die Cacheinvalidierung des Hosts können eine neue Abfrage auslösen.

### Was passiert ohne passendes ZIP-Asset?

Die Engine nutzt das Sourcearchiv des tatsächlichen Release-Tags. Ein passendes vorhandenes Core-Angebot darf genau diese Quelle auch bei bevorzugtem Asset auswählen; Versions- und Archivprüfungen gelten weiterhin. Beliebige Branches oder andere Tags werden abgewiesen.

## Einbindung

### Wer prüft das tatsächliche Paket?

Die Engine prüft tatsächliche Hauptdateiidentität, exakte Update URI, exakte Angebotsversion, Vorwärtsupdate und Plattformanforderungen vor dem Austausch, auch bei Sammel- und programmatischen automatischen Updates. Zusätzliche Hostprüfungen bleiben möglich.

## Sicherheit

### Wo liegt der Token?

In geschützter Installationskonfiguration, aus der ihn der Provider bei der Anfrage liest. Er darf nicht in Plugin-Dateien, öffentlichen Repositories, ZIPs, URLs oder Metadaten eingebettet sein.

## Library

### Ersetzt die Library den Host-Updater?

Nein. Die Library übernimmt Entdeckung und Erstinstallation aus ihrem Katalog. Installierte Plugins nutzen normale WordPress-/GitHub-Updates unabhängig davon. Ihr Aktualisieren-Button verwendet das vorhandene Core-Angebot. Für das abgestimmte Verhalten sind beide aktualisierten Komponenten nötig; alte eingebettete Kopien werden nicht automatisch ersetzt.

## Katalogupdates

### Steuert die Katalogfreigabe Updates installierter Plugins?

Nein. In 2.4.0 verwenden normale Updates das konfigurierte GitHub-Repository und Core-Angebot unabhängig vom Katalog. Die Library prüft weiterhin ihre freigegebenen Erstinstallationspakete. Alte eingebettete Updaterkopien benötigen ein gezieltes Komponentenupdate.

### Was kann ich bei fehlgeschlagener Katalogfreigabe tun?

Fehler bei der Katalog-Erstinstallation gehören zur Library. Mit den abgestimmten neuen Komponenten sperren sie keine normalen Updates bereits installierter Plugins. Bei einem normalen Updatefehler die WordPress-Angebote aktualisieren und den Hosthinweis beachten; gegebenenfalls private Zugangsdaten prüfen, ohne Tokens oder rohe Protokolle weiterzugeben.
