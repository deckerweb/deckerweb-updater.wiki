# Testing

[Deutsch](Testing-de)

Run `python3 tools/test.py` with PHP 8.1 or later for syntax, normal/security regressions, baseline public behavior and mixed loading. Select PHP with `--php=/path/to/php`. Run `python3 tools/test.py --wordpress=/absolute/disposable/wordpress --report=test-results.json` only in an explicitly disposable site. The runner creates/removes neutral fixture plugins/users and restores update offers; never point it at a customer site.

Tests separate old API mocks from real WordPress candidate/nonce checks, native Core replacement and native Requests/cURL streaming. Legacy release/package/diagnostic/cleanup callbacks must never run in 2.4.0, whether returning old data, denial, null, false or exceptions. Catalog state must not alter the GitHub/Core result. Candidate identity, exact offered version, forward update and actual WP/PHP requirements must still fail closed.

`tests/candidate-wordpress-240.php` validates actual extracted headers without a host validator. `tests/native-updates-240.php <wp> <single|bulk|automatic> [version|php]` uses the normal public Core download, accepts a valid forward update and preserves installed code for wrong-version/incompatible-PHP packages. Programmatic automatic calls are not cron or active-plugin fatal-error rollback acceptance.

`tests/authorization-wordpress-231.php` checks the actual admin callback with real capabilities/nonces and per-user persistence. `tests/private-transport-wordpress-231.php <wp> http://127.0.0.1:PORT` needs the fixture server in tests/http-fixture/router.php. It uses native Core/Requests/cURL streaming with synthetic auth and a final endpoint rerouted to loopback. It does not prove real GitHub DNS/TLS or real PAT permissions. The runner starts and stops that loopback fixture automatically.

Combined tests with Library 1.3.0 must cover online/offline/expired/unavailable/older catalogs, newer installed versions, native offers and Update-button routing, first-install package checks, old helper loaded first, old updater/new Library and new updater/old Library. The Library owns these catalog installation and mixed election tests; standalone updater tests are not a full Library acceptance.

GitHub Actions supplies PHP 8.1/8.2/8.4 with WordPress 6.7/latest on disposable MySQL, syntax and focused WPCS security rules. Composer dependencies are locked. The workflow has read-only repository permissions and no deployment steps. A prepared workflow is not a successful hosted run. `composer check-security` covers escaping, nonce and validated-input rules, not complete WPCS formatting. Plugin Check on the final combined host package remains separate. See [validation limits](Validation).

`tests/source-equivalence-240.php <runtime>` adds exact-tag source-offer cases with and without a v prefix, missing offers, wrong versions/targets/refs, unattested URLs, conflicting preferred-asset offers and unchanged private authorization. These are synthetic unit checks; native archive replacement is a separate joint acceptance.
