# FAQ by topic

[Deutsch](FAQ-de)

## Getting started

### Do I install a separate updater plugin?

No. The host embeds a pinned version. Use the host plugin’s normal installation and update steps.

### Do public updates need a GitHub token?

No. Public repositories remain unauthenticated. Only configured private repositories need credentials.

## Updates

### Can I update from a private repository?

Yes. The host must enable private mode and provision a repository-bound provider. A fine-grained PAT with Contents read and Metadata read supports the tested release and archive endpoints.

### Does the updater enable automatic updates?

No. It supports the normal WordPress update engine. Automatic-update preferences remain with WordPress and the host.

## Integration

### Can several plugins embed V2?

Yes. From 2.2.1, updated adapters use the class returned by their pinned runtime include. They work even when a different plugin loaded an older V2 class first. Old adapters need migration to this include contract; replacing the PHP file alone is insufficient. See integration for the exact steps.

## Localization

### Is there an extra textdomain?

No. Updater strings are merged into the host’s catalogs and translated through a host callback.

## Security

### What happens when a token is revoked?

Private downloads are rejected even if metadata is still cached. A rejected download does not replace the installed plugin; activation behavior remains the responsibility of the calling host workflow.

## Updates

### When does metadata refresh?

Successful metadata is cached for 30 minutes, failures for 10 minutes. WordPress schedules checks; manual refresh and the host’s cache invalidation can trigger another lookup.

### What if a release has no matching ZIP asset?

The engine uses the release’s repository source archive when valid. The host must still validate the archive as an installable plugin.

## Integration

### Who validates the actual package?

The engine checks the main file and normalizes directories. Full identity, offered version and platform checks are host responsibilities, including the special Core bulk context.

## Security

### Where is the token stored?

In protected installation configuration, read by the provider at request time. It must not be embedded in plugin files, public repositories, ZIPs, URLs or metadata.

## Library

### Does the Library replace the host updater?

No. Catalog discovery and installed-plugin updates are separate responsibilities. A Library catalog display cache must not dictate the host updater’s refresh interval.

## Catalog updates

### Why can a normalized ZIP differ from the catalog checksum?

The catalog hash identifies the original release ZIP. Rebuilding it changes archive bytes. Version 2.3.0 verifies the original first and compares every installable path and file content in the rebuilt ZIP; it does not accept changed plugin contents. See [integration](Integration).

### What can I do when catalog approval fails?

Retry a temporary network failure later. If the host connects the optional Library 1.2.0 diagnosis callback, the native update error identifies the stage and a safe reason. Older integrations show a generic error. A failed or denied approval never enables a direct fallback; ask the plugin maintainer if it persists, without sharing tokens or raw HTTP logs.
