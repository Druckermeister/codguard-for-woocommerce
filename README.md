# CodGuard for WooCommerce

The WordPress integration for CodGuard. The plugin is displayed as **CodGuard**; its WordPress.org slug and translation domain are `codguard`.

## Requirements

- WordPress 5.0 or later
- WooCommerce 4.0 or later
- PHP 7.4 or later
- CodGuard API credentials

`README.txt` is the WordPress.org listing readme. `TESTING.md` contains the manual test checklist.

## Development

Install development tools with `composer install`. Composer dependencies are development-only and are not included in plugin release packages. GitHub Actions checks PHP syntax on pushes and pull requests.

## Releases

1. Update the plugin header version, `CODGUARD_VERSION`, and the `Stable tag` in `README.txt` to the same value.
2. Add the release notes to `CHANGELOG.md`.
3. Push a version tag in the form `vX.Y.Z`.

The release workflow creates a clean GitHub release ZIP containing only the installable `codguard/` plugin directory. Use that ZIP for manual installation or plugin checks; do not upload the raw repository or GitHub source archive. WordPress.org publishing is disabled by default. After the plugin is approved and SVN access is available, set the repository variable `WPORG_DEPLOY_ENABLED` to `true` and add the `SVN_USERNAME` and `SVN_PASSWORD` Actions secrets. Tagged releases will then deploy to the `codguard` WordPress.org plugin repository, where WordPress provides native updates.

GitHub release ZIPs are for manual installation and do not provide automatic updates.
