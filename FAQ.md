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

The engine uses the source archive for the actual release tag. A matching existing Core offer may also select that exact source even when an asset is preferred; version and archive checks still apply. Arbitrary branches or other tags are rejected.

## Integration

### Who validates the actual package?

The engine validates the actual main-file identity, exact Update URI, exact offered version, forward update and platform requirements before replacement, including bulk and programmatic automatic contexts. Additional host checks remain supported.

## Security

### Where is the token stored?

In protected installation configuration, read by the provider at request time. It must not be embedded in plugin files, public repositories, ZIPs, URLs or metadata.

## Library

### Does the Library replace the host updater?

No. The Library handles discovery and first installation from its catalog. Installed plugins use normal WordPress/GitHub updates independently of that catalog. Its Update button uses the existing Core offer. Both updated components are required for the aligned behavior; old embedded copies are not automatically replaced.

## Catalog updates

### Does catalog approval control updates of installed plugins?

No. In 2.4.0 normal updates use the configured GitHub repository and Core offer independently of the catalog. The Library still verifies its approved first-install packages. Old embedded updater copies need a deliberate component update.

### What can I do when catalog approval fails?

Catalog first-install failures belong to the Library. They do not gate normal updates of an already installed plugin when using the aligned new components. For a normal update failure, refresh the WordPress offers and follow the host error; check private credentials where relevant without sharing tokens or raw logs.
