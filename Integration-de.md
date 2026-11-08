# Host-Einbindung

[English](Integration)

## Updater fest einbinden

`runtime/deckerweb-github-release-updater-v2.php` in den Host übernehmen. Nach Initialisierung der Hostübersetzungen registrieren, gewöhnlich auf `init`. Stabilen Pluginordner und Hauptdateinamen erhalten. Update URI muss exakt der konfigurierten URL `https://github.com/OWNER/REPOSITORY` ohne abschließenden Slash entsprechen.

```php
$updater_class = require __DIR__ . '/deckerweb-github-release-updater-v2.php';
$updater = new $updater_class($main_file, $repository, $name, $description, $artwork, $options);
$updater->register();
```

Die von `require` gelieferte Klasse verwenden, auch bei wiederholtem Include. Nicht per `class_exists` den alten V2-Alias auswählen und nicht den booleschen Rückgabewert eines wiederholten `require_once` nutzen. Die versionsbezogene Implementierung heißt Runtime_2_4_0; stabile V2-Authentifizierungsschnittstelle und alte Aliasse bleiben kompatibel. Frühere Runtime-Instanzen und Hooks anderer Plugins werden nicht ersetzt.

## Normale Updates sind unabhängig vom Katalog

Der Updater ermittelt Releases installierter Plugins regulär über GitHub und WordPress. Online-/Offline-Einstellung der Library, ältere Katalogversionen, Rücknahme aus dem Entdeckungskatalog und Katalogfehler begrenzen weder normale Updateangebote noch Updatepakete. Diese Trennung ist beabsichtigt: Die Katalogfreigabe einer Erstinstallation ist nicht mehr die Freigabe eines Updates installierter Plugins.

Die Library verantwortet Entdeckung, Katalogmetadaten und Erstinstallation ihrer geprüften Pakete. Installierte Version, Aktualisierungsstatus und Aktualisieren-Button verwenden das vorhandene Core-Updateangebot und den nativen Updateablauf. Allein das Öffnen der Library darf keine zusätzlichen GitHub-Abfragen auslösen. Öffentliche normale Downloads übernimmt Core; private Downloads verwenden dieselbe Update-Engine mit repositorygebundener Authentifizierung und begrenztem Transport. Private Authentifizierung und tatsächliche Kandidatenprüfungen werden nicht umgangen.

Bestehende Adapter dürfen release_provider, package_provider, diagnostic_provider und package_cleanup weiterhin übergeben. Version 2.4.0 führt diese überholten Callbacks bewusst nicht aus und hält sie nicht vor, auch wenn sie null, false, veraltete Daten oder Ausnahmen liefern würden. Ihre Werte beeinflussen normale Updates nicht. Kein zusätzlicher Bereinigungs-Callback oder Paket-Lease je Plugin ist nötig. Dateien einer Library-Erstinstallation bleiben Library-Aufgabe; temporäre öffentliche Core- und private Updaterdownloads folgen ihrem eigenen Bereinigungsablauf.

`UPDATES_INDEPENDENT_OF_CATALOG` ist true. `SUPPORTS_CATALOG_PROVIDER` bleibt ausschließlich true, damit alte Hostprüfungen ihre Adapteroptionen weiter akzeptieren; es aktiviert keinen Katalogupdater mehr. Katalogdiagnose- und normalisierte Katalogpaket-Capabilities sind false. Neue Integrationen übergeben nur aktive Optionen und hängen nicht von dieser veralteten Prüfung ab. examples/catalog-provider.php liefert ein leeres kompatibles Optionsarray.

## Gemischte Komponentenstände

Neuer Updater mit alter Library/altem Helper: Alte Katalogcallbacks werden zentral ignoriert. Bestehende globale Library-Hooks müssen Plugins mit eigener exakter Update URI durchreichen. Library 1.3.0 mit altem Updater: Die kompatible Releasemethode muss ausdrücklich false liefern, damit die alte Engine unabhängig vom Katalogzustand ihren bekannten Direktmodus nutzt. Das ist ein autorisierter Zuständigkeitswechsel, keine pauschale Umdeutung beliebiger Ablehnung in einen Direktdownload.

Beide abgestimmten Komponentenstände bilden die unterstützte Kombination. Eine veröffentlichte Komponente ersetzt keine eingebetteten alten Kopien oder laufenden Instanzen. Unveränderte Installationen ausschließlich alter Komponenten werden nicht automatisch repariert. Alte Host-Source-Validatoren und Aktivierungsabläufe bleiben im jeweiligen Host zu prüfen.

## Verbindliche Paketprüfung

Die Runtime prüft tatsächliche entpackte Header vor dem Verschieben der Quelle oder Ersetzen installierten Codes. Plugin Name muss unverarbeitet dem installierten Namen entsprechen. Text Domain muss in beiden Kopien dem stabilen Slug entsprechen; installierte und neue Update URI müssen exakt zum Repository passen. Version muss dem exakt an den Download gebundenen Release oder dem exakt passenden Core-Angebot entsprechen und neuer als installiert sein. Requires at least und Requires PHP sind tatsächlich im Kandidaten verpflichtend, müssen numerische Versionen enthalten und zur laufenden Plattform passen. Hauptdateien über 1 MiB werden abgewiesen; Headerauswertung erfolgt in den ersten 8 KiB. Kandidaten-PHP wird zur Prüfung niemals ausgeführt.

Die Prüfungen gelten für Einzel-, Sammel- und programmatische automatische Updates einschließlich Core-Bulk-Metadaten ohne type/action. Zusätzliche Hostvalidatoren und bestehende Aktivierungsabläufe erhalten. Absichtliche Umbenennungen und ältere Plugins ohne passende Header benötigen eine gesondert geprüfte Migration. Die Runtime aktiviert keine Plugins, plant keine automatischen Updates und verspricht keinen vollständigen Fatalfehler-Rollback aktiver Plugins.

## Hostübersetzungen, Grafiken und private Authentifizierung

examples/host-translations.php mit wörtlicher Host-Textdomain verwenden, host-strings in Du-/Sie-Kataloge übernehmen und Host-MO-Dateien kompilieren. Keine zusätzliche Komponenten-Textdomain. Übersetzung erfolgt bei der Ausgabe in der geladenen Oberflächensprache; Tokens und übersetzte UI-Texte gelangen nicht in Metadatencaches. Einige ältere Katalogtexte bleiben zur Übersetzungskompatibilität in der Vorlage; die neue Engine gibt keine Katalogdiagnosen aus.

Vorhandene lokale Icons/Banner als artwork übergeben: Icons svg/1x/2x/default, Banner low/high. Host-Changelog und Dokumentationslinks erhalten. Weitere aktive Konstruktoroptionen sind private, auth, translate, private_download_limit und private_download_budget.

Private Downloads sind standardmäßig auf 20 MiB und insgesamt 60 Sekunden für die gesamte Redirectkette begrenzt, mit höchstens vier Anfragen und 30 Sekunden je Anfrage. Konfigurierbar sind 1 KiB–100 MiB und 1–120 Sekunden. Streams sind auf die Grenze plus ein Byte begrenzt; anschließend werden regulärer Dateityp, tatsächliche Bytezahl, Content-Length und Gesamtzeit geprüft. Dekomprimierung ist deaktiviert. Fehlgeschlagene private Downloads löschen ihre eigene Datei. Lokale PHP-Filter/-Transporte und Prozessabbrüche liegen außerhalb einer absoluten Ressourcen-/Bereinigungsgarantie.

Credentials serverseitig provisionieren und auf das benötigte Repository beschränken, niemals in Plugin-Code, ZIPs, Git oder URLs ausliefern. Siehe [Authentifizierung](Authentication-de). Bestehende PHP-8.1-Untergrenze und hostabhängige WordPress-Anforderungen erhalten; höhere Hostanforderungen bleiben maßgeblich.


Ein normales Core-Angebot darf statt des bevorzugten Release-Assets das exakte öffentliche GitHub-Sourcearchiv verwenden, wenn GitHub-Releasemetadaten dieses Archiv für den tatsächlichen Release-Tag belegen. Installierter Pluginschlüssel, angefordertes Paket und Angebotsversion müssen exakt passen. Der Tagpräfix wird nicht geraten: v1.2.0 und 1.2.0 sind unterschiedliche Refs, sofern die Metadaten nicht genau diesen Ref auswählen. Branches, andere Tags/Repositories, URL-Credentials, Queries und Fragmente gelten nicht als gleichwertig. Private erhält keine zusätzliche Paketfreigabe. Die tatsächlichen Kandidatenprüfungen bleiben verpflichtend. Eine widersprechende Core-Version weist auch das bevorzugte Asset ab.
