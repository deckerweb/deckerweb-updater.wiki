# Integration im Host Plugin

[English](Integration)

V2.2.1 wird als eingebettete Komponente mit festgelegtem Versionsstand übernommen. Das ZIP ist kein aktivierbares WordPress-Plugin. Hauptdatei, stabilen Plugin-Slug und exakte GitHub-Update-URI im jeweiligen Host prüfen. Nach dem Start der Hostübersetzungen auf init registrieren; Vorlage: examples/host-adapter.php.

## Eine Textdomain pro Host

examples/host-translations.php übernehmen, example-host durch die feste Host-Textdomain ersetzen und die literalen __()-Aufrufe in die Host-POT extrahieren. Du-/Sie-Einträge aus host-strings in die Host-PO übernehmen und deren MO-Dateien neu erstellen. Der Updater lädt keine zusätzliche Domain. Übersetzung erfolgt über den Callback pro Instanz erst bei der Ausgabe. Icons, sprachabhängige Banner, strukturierter Footer-Changelog und Wiki-Verlinkung bleiben Hostfunktionen.

## Private Repositories

Als Optionen private=true und einen AuthProvider übergeben. Der EnvironmentAuthProvider erhält die exakte Repository-URL und den Namen der sicher serverseitig provisionierten Umgebungsvariable. Nur benötigte Repositories und Contents: read auswählen; Metadata: read belassen. Token nicht in Plugin-Dateien, ZIPs, Git, Metadaten oder URLs speichern. PHP-FPM muss das Secret tatsächlich erhalten. Externes HTTP-Debugging muss Authorization-Header und signierte URLs redigieren.

Rotation: Ersatz prüfen, clear_cache() aufrufen, WordPress-Updatecache leeren und erneut prüfen; danach alten Token widerrufen und aus der Secretkonfiguration entfernen. Die private Downloadberechtigung wird trotz gültigem Metadatencache beim tatsächlichen Download geprüft.

## Klassenladung und Paketprüfung

Ab 2.2.1 die festgelegte Runtime des Hosts mit `require` einbinden und den zurückgegebenen Klassennamen verwenden:

```php
$updater_class = require __DIR__ . '/deckerweb-github-release-updater-v2.php';
$updater = new $updater_class($main_file, $repository, $name, $description, $artwork, $options);
```

Die Einbindung nicht mehr mit `class_exists` auf den alten V2-Namen überspringen. Für den Rückgabewert kein `require_once` verwenden: Bei Wiederholung liefert es einen booleschen Wert statt der Implementierungsklasse. Die Datei schützt ihre Deklarationen selbst und liefert bei wiederholtem `require` sowie bei eingebetteten Kopien an unterschiedlichen Pfaden zuverlässig ihre festgelegte Runtime zurück.

Die Implementierung verwendet einen eigenen Namensraum je Release. Diesen nicht im Host festschreiben, sondern den Rückgabewert verwenden. Bereits geladene alte V2-Klassen bleiben erhalten. Ist der alte Name frei, erhält er einen Kompatibilitätsalias für ältere Hostadapter. Ist er bereits belegt, nutzen aktualisierte Adapter trotzdem ihre eigene zurückgegebene Runtime. Keine fremden Hooks oder Instanzen werden ersetzt. Die stabile V2-Authentifizierungsschnittstelle bleibt für bestehende Provider erhalten.

Private-/Übersetzungs-/Katalogfähigkeiten an der zurückgegebenen Klasse prüfen. Sicheren Hosthinweis und vollständige Paketprüfung erhalten. Nur die Datei auszutauschen, ohne den Adapter anzupassen, behebt das Ladereihenfolgeproblem nicht. Unveränderte ältere Adapter behalten bis zur Umstellung ihr bisheriges Auswahlverhalten. Metadatencaches anderer Implementierungsversionen werden nicht übernommen; alte Transients laufen regulär ab.

Die Engine prüft Hauptdatei und Archivverzeichnis. Die vollständige Identitäts-, Update-URI-, Angebotsversions- und WP-/PHP-Prüfung gehört zum Hostadapter und muss vor Austausch erfolgen. Einzel- und Bulkpfad berücksichtigen: Core lässt bei Bulk je Paket type/action weg. Nur matching Pluginbasename und tatsächlicher Plugin_Upgrader mit bulk=true ohne widersprechende Felder legitimieren diesen Sonderfall. Vorlage: examples/host-update-context.php.

Aktivierung, Reaktivierung, Uninstall und Fehlerlifecycle je Host prüfen. Der Updater aktiviert keine Plugins und schaltet keine automatischen Updates ein. Beispiele sind Integrationsvorlagen und ersetzen keine vorhandenen Host-Sicherungen.

Den freigegebenen Stand zunächst auf Testinstallationen des jeweiligen Hosts integrieren. Für jedes Hostrelease Public/Private, Einzel/Bulk/Auto, Locale-Wechsel, fehlerhafte Pakete sowie parallele ältere/neue Updaterkopien prüfen. Die vollständige technische Anleitung steht in INTEGRATION.md; die Abnahmegrenzen in VALIDATION.md.


## Öffentliche Kataloganbieter

Version 2.2.0 stellt SUPPORTS_CATALOG_PROVIDER bereit. Übergib beide Callbacks release_provider und package_provider nur für öffentliche Repositories in den Optionen. Der Release-Callback erhält (Repository-URL, Plugin-Basisdatei, fresh als booleschen Wert). false ist ausschließlich für einen ausdrücklich deaktivierten Katalog mit direktem GitHub-Modus vorgesehen; null steht für fehlende oder verweigerte Freigabe. Ein freigegebenes Array enthält version (drei numerische Bestandteile), package (Release-Asset-URL desselben Repositories), sha256 (64 kleine Hexadezimalzeichen) sowie optional notes, published, requires_wp und requires_php als Zeichenketten. Verweigerung und Provider-Ausnahmen führen nicht still zu einem direkten Download.

Der Paket-Callback erhält (Repository-URL, Plugin-Basisdatei, Paket-URL) und liefert einen temporären ZIP-Pfad oder WP_Error. Er ist für sicheren Download und Bereinigung fehlgeschlagener temporärer Dateien verantwortlich. Vor dem Vorgang fragt der Updater die Freigabe frisch ab, prüft die unveränderte Angebots-URL und prüft das freigegebene Original sowie gegebenenfalls die normalisierten Inhalte unabhängig, wie unten beschrieben. Provider-Fehler werden durch feste Texte ohne Zugangsdaten oder Ausnahmedetails ersetzt. Die Identitäts- und Anforderungsprüfungen des Hosts bleiben erforderlich. Im Private-Modus sind Katalog-Callbacks nicht zulässig.

## Zusammenspiel mit Git Updater

Der Updater erkennt aktive Git-Updater- und historische GitHub-Updater-Identitäten lokal. Berechtigte Administratoren sehen auf Plugin-, Update- und Library-Seiten einen gemeinsamen Hinweis; seine Ausblendungskennung wird mit der Library geteilt. Das Ausblenden gilt je Nutzer und erkanntem Versions-/Aktivierungsstand. Es erfolgen weder Netzwerkabfragen zur Erkennung noch automatische Deaktivierungen. Bei einem fehlgeschlagenen Vorgang deaktiviere Git Updater vorübergehend und versuche es erneut. Aktiviere ihn danach wieder, wenn andere Erweiterungen ihn benötigen. Eine dauerhafte Deaktivierung ist erst sinnvoll, wenn alle betroffenen Plugins und Themes einen anderen zuverlässigen Updateweg besitzen. Der Hinweis garantiert keine Kompatibilität und verändert keine fremden Hooks.


## Cache-Bereinigung beim Deinstallieren

Der Metadatencache berücksichtigt die festgelegte Implementierungsversion. In der vorhandenen geschützten Uninstall-Routine die Runtime mit `require` laden und `$updater_class::clear_repository_cache($repository)` aufrufen. Das entfernt öffentliche/private Caches der aktuellen Implementierung sowie die historischen unversionierten Schlüssel genau dieses Repositorys. Es werden keine Update-Hooks registriert und keine Zugangsdaten benötigt. Einträge anderer Implementierungsversionen verfallen nach ihrer ursprünglichen Lebensdauer von 10/30 Minuten. Bestehende getrennte Bereinigung von Einstellungen und WordPress-Update-Transients erhalten. `examples/host-cache-cleanup.php` an den echten Include-Pfad und das Repository anpassen; die Vorlage ersetzt nicht die Uninstall-Routine des Hosts.


## Integrität von Katalogpaketen ab 2.3.0

Der Freigabehash gehört zum ursprünglich heruntergeladenen ZIP, nicht zum normalisierten ZIP der Library. Während des bestehenden Paket-Provider-Aufrufs beobachtet der Updater ausschließlich eine erfolgreiche gestreamte WordPress-HTTP-Antwort für die exakt freigegebene URL. Er prüft deren ursprünglichen SHA-256 und erstellt im Arbeitsspeicher eine Zuordnung installierbarer Pfade zu Prüfsummen ihrer Dateiinhalte. Ein neu erstelltes ZIP wird nur bei vollständiger Übereinstimmung akzeptiert. Andere Kompression, Zeitstempel und entfernte Finder-Metadaten verursachen keinen falschen Prüfsummenfehler; geänderte, fehlende oder zusätzliche installierbare Dateien schon.

Es gibt keinen zusätzlichen Paketabruf, keine Entpackung, keinen dauerhaft gespeicherten Prüfnachweis und keinen Eingriff in andere HTTP-Handler. Temporäre Beobachter werden in `finally` entfernt. Eigene Provider, die die exakt freigegebenen Originalbytes zurückgeben, behalten ihren bisherigen SHA-256-Vertrag. Ein verändertes ZIP ohne unabhängig beobachtetes freigegebenes Original wird abgewiesen. Der Inhaltsvergleich benötigt PHPs ZipArchive-Erweiterung, ebenso wie die Normalisierung der Library; ein Provider mit unveränderten Originalbytes benötigt sie dafür nicht.

Die Normalisierungsprüfung begrenzt jedes ZIP auf 20 MiB, entpackte Inhalte auf 80 MiB, die Einträge auf 3.000, einzelne Pfade auf 4.096 Bytes und alle Pfadnamen zusammen auf 1 MiB. Unsichere Pfade, doppelte Einträge, Links/Spezialdateien, fremde Wurzelordner und fehlende Host-Hauptdateien werden abgewiesen. Zurückgegebene normalisierte ZIPs dürfen keine Finder-Metadaten enthalten. Diese Grenzen ersetzen nicht die Identitäts-, Angebotsversions- und Plattformprüfung des Hosts.

## Optionale sichere Katalogdiagnosen

`SUPPORTS_CATALOG_DIAGNOSTICS` und `SUPPORTS_NORMALIZED_PACKAGES` kennzeichnen die ergänzenden Fähigkeiten von 2.3.0. Bestehende Release-/Paket-Callbacks behalten ihre Signaturen und ihre array/null/false-Bedeutung. Mit Library 1.2.0 liefert ein zusätzlicher `diagnostic_provider(repository, plugin_file, operation)` den aktuellen Fehler genau dieses Ziels. `operation` ist `catalog` oder `package`; der Adapter liest die zweiparametrige Library-Methode `updater_diagnostic(repository, plugin_file)`. Der Updater prüft die gemeldete Stufe unabhängig. Siehe [Katalogadapter](https://github.com/deckerweb/deckerweb-updater/blob/main/examples/catalog-provider.php).

```php
$catalog_options = require __DIR__ . '/catalog-provider.php';
$options = array_merge($options, $catalog_options($library));
// $options an die festgelegte Updater-Klasse des Hosts übergeben.
```

Ein bereits ausgewähltes Library-Objekt verwenden und den Übersetzungs-Callback des Hosts erhalten. Das Beispiel sichert `updater_diagnostic` mit `method_exists` ab; Library 1.1.0 bleibt mit generischem Rückfalltext unterstützt. Der Updater wählt oder ersetzt keine Library-Runtime. Der private Modus verwendet diese öffentlichen Katalog-Callbacks nicht.

Erkannte Stufen sind Katalogfreigabe, Paketdownload, Prüfsummenprüfung und Archivprüfung. Erkannte Ursachen sind Netzwerk, Zeitüberschreitung, DNS, TLS, erfolglose HTTP-Antwort, ungültiger Inhalt, abweichende Prüfsumme und ungültiges Archiv/Identität. Zurückgegeben werden ausschließlich feste, vom Host übersetzbare Meldungen, erlaubte Stufen-/Ursachenkennungen und optional ein ganzzahliger HTTP-Fehlerstatus (400–599). Fremde Meldungen, URLs, Header, Dateisystempfade und zusätzliche Fehlerdaten werden verworfen. Der Diagnoseabruf verursacht keine HTTP-Anfrage und erfolgt nur nach einem Fehler. Fehlende, ungültige oder unpassende Diagnosen erhalten einen sicheren generischen Rückfalltext. Der native Fehlercode bleibt `ddw_ghru_catalog`.

Eine verweigerte/nicht verfügbare Freigabe (`null`) oder Provider-Ausnahme stoppt das Update. Ausschließlich ausdrückliches `false` bedeutet: Der Katalog ist deaktiviert und der direkte GitHub-Modus gilt. Eine Diagnose erteilt niemals eine Freigabe oder erlaubt einen Ersatzdownload.
