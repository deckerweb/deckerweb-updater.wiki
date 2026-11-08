# Tests

[English](Testing)

`python3 tools/test.py` mit PHP ab 8.1 führt Syntax-, normale Sicherheits-/Baseline-Regressionen und gemischte Ladereihenfolgen aus. PHP mit `--php=/pfad/zu/php` auswählen. `python3 tools/test.py --wordpress=/absolutes/wegwerf-wordpress --report=test-results.json` ausschließlich in einer ausdrücklich entbehrlichen Testinstallation verwenden. Der Runner erzeugt/entfernt neutrale Testplugins/-nutzer und stellt Updateangebote wieder her; niemals auf Kundensites richten.

Tests trennen alte API-Mocks von echten WordPress-Kandidaten-/Nonceprüfungen, nativem Core-Austausch und nativem Requests/cURL-Streaming. Alte Release-/Paket-/Diagnose-/Cleanup-Callbacks dürfen in 2.4.0 nie laufen, auch nicht mit alten Daten, Ablehnung, null, false oder Ausnahmen. Katalogzustände dürfen das GitHub-/Core-Ergebnis nicht verändern. Identität, exakte Angebotsversion, Vorwärtsupdate und tatsächliche WP-/PHP-Anforderungen müssen weiterhin sicher ablehnen.

`tests/candidate-wordpress-240.php` prüft tatsächliche entpackte Header ohne Hostvalidator. `tests/native-updates-240.php <wp> <single|bulk|automatic> [version|php]` verwendet den normalen öffentlichen Core-Download, nimmt ein korrektes Vorwärtsupdate an und erhält installierten Code bei falscher Version/inkompatiblem PHP. Programmatische automatische Aufrufe sind keine Cron-/aktive Fatalfehler-Rollback-Abnahme.

`tests/authorization-wordpress-231.php` prüft den tatsächlichen Admin-Callback mit echten Berechtigungen/Nonces und nutzerbezogener Speicherung. `tests/private-transport-wordpress-231.php <wp> http://127.0.0.1:PORT` benötigt den Fixtureserver tests/http-fixture/router.php. Die Suite nutzt natives Core-/Requests/cURL-Streaming mit synthetischer Authentifizierung und auf Loopback umgeleitetem letzten Endpunkt. Sie belegt weder echtes GitHub-DNS/TLS noch reale PAT-Rechte. Der Runner startet und beendet diese Loopback-Fixture automatisch.

Gemeinsame Tests mit Library 1.3.0 müssen Online-/Offline-/abgelaufene/nicht verfügbare/ältere Kataloge, neuere installierte Versionen, native Angebote und Aktualisieren-Button, Erstinstallationsprüfung, zuerst geladenen alten Helper sowie alte/neue Komponenten in beiden Richtungen abdecken. Kataloginstallation und gemischte Library-Auswahl gehören zur Library-Abnahme; eigenständige Updatertests ersetzen diese nicht.

GitHub Actions liefert PHP 8.1/8.2/8.4 mit WordPress 6.7/latest auf entbehrlichem MySQL, Syntax- und gezielte WPCS-Sicherheitsprüfungen. Composer-Abhängigkeiten sind festgeschrieben. Der Workflow hat nur lesende Repositoryrechte und keine Deploymentschritte. Ein vorbereiteter Workflow ist kein erfolgreicher gehosteter Lauf. `composer check-security` prüft Escaping, Nonces und validierte Eingaben, keine vollständige WPCS-Formatierung. Plugin Check am finalen gemeinsamen Hostpaket bleibt separat. Siehe [Prüfgrenzen](Validation-de).

`tests/source-equivalence-240.php <runtime>` ergänzt genaue Source-Angebote mit/ohne v-Präfix, fehlende Angebote, falsche Versionen/Ziele/Refs, unbelegte URLs, widersprechende bevorzugte Assets und unveränderte private Autorisierung. Das sind synthetische Unitprüfungen; nativer Archivaustausch wird separat gemeinsam abgenommen.
