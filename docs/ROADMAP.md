# Roadmap / Backlog

This plugin should stay small, stateless, and easy to audit. Items here are
intentionally conservative: they improve maintainability or operational assurance
without expanding the runtime policy surface.

## Completed

- ✓ **External release verification** — GitHub Release zips now include a SHA-256
  checksum and build-provenance attestation (see
  `docs/SUPPLY-CHAIN-SECURITY.md`). Operators can verify release assets independently;
  the automatic Plugin Update Checker path still relies on HTTPS and exact asset-name
  selection rather than verifying the checksum or attestation itself.

## Backlog

- **PHP 8.1 floor (planned, no release assigned).** Raise the minimum from PHP 7.4
  to 8.1 in a future minor release, with an upgrade notice, never in a patch
  release. PHP 7.4 stays supported until then, for backward compatibility. Update
  the plugin header, `readme.txt`, `composer.json` (then `composer update --lock`),
  the README, the PHPCompatibility `testVersion`, and the CI matrix together.
- Keep dependency maintenance boring and regular. Prefer semver-safe updates first
  (for example PHPStan patch releases), and evaluate major PHPUnit/PHPCS upgrades
  separately so the PHP 7.4 runtime-compatibility policy remains clear.
- Preserve the one-file production architecture unless the main plugin file grows
  enough that auditability suffers. If it ever splits, keep security decisions as
  pure functions and keep WordPress glue thin.
