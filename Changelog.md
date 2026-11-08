# Changelog

[Deutsch](Changelog-de)

The updater was previously used as V1 and V2 within deckerweb plugins. Its standalone release history in this repository begins with version 2.1.0.

### 2.4.0 · 2026-11-08

- **Improved:** Installed plugins receive normal WordPress updates independently of the Library catalog setting, catalog version or catalog availability.

- **Improved:** Reproducible WordPress security and native update tests with a continuous integration workflow.

- **Fixed:** Private downloads now enforce size and total-time limits, including redirects and failed streams.

- **Fixed:** Update packages must match the plugin identity, offered version and actual platform requirements before replacement.

- **Fixed:** Rejected catalog packages are cleaned by their owner without deleting foreign files.

### 2.3.0 · 2026-11-02

- **New:** Safe, optional catalog diagnostics explain the failed update stage using the host’s translations.

- **Improved:** Normalized catalog ZIPs are checked against all installable contents of the independently verified original without another download.

- **Fixed:** Library-normalized packages no longer fail solely because ZIP compression or metadata changed the archive bytes.

- **Misc:** Integration examples and bilingual documentation cover package integrity, safe diagnostics and older Library versions. PHP 8.1 and host-dependent WordPress requirements remain unchanged.

### 2.2.1 · 2026-10-21

- **Fixed:** Updated host integrations use their pinned updater even when another plugin has already loaded an older V2 implementation.

- **Improved:** Release metadata caches are separated by implementation version, repository and public/private mode.

### 2.2.0 · 2026-10-21

- **New:** Optional public catalog providers verify fresh release approval and the downloaded package checksum.

- **Improved:** A shared, dismissible administrator notice helps identify possible conflicts with active Git Updater installations.

- **Fixed:** Configuration error messages are escaped, malformed update contexts are ignored, and public package URLs are validated more strictly.

- **Misc:** Expanded inline API documentation and host translation templates.

### 2.1.0 · 2026-10-06

- **New:** Private GitHub updates through a repository-bound authentication provider.

- **New:** Updater messages use the host plugin’s existing textdomain, including German Du/Sie catalogs.

- **Improved:** Authenticated release assets and source archives share the native WordPress update workflow.

- **Improved:** Token rotation supports explicit metadata-cache invalidation.

- **Fixed:** Private downloads and archive normalization handle Core’s per-package bulk context.

- **Misc:** Existing public calls, local artwork and release information remain supported.
