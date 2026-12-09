# Changelog

## [1.4.6] - 2026-12-09

### Changed
- Tested up to WordPress 7.2.
- Development dependencies updated for open security advisories (build tooling only; the plugin code is unchanged).

## [1.4.5] - 2026-10-24

### Fixed
- With "Disable XML-RPC" on, no XML-RPC method is offered any more, so the whole protocol is switched off as the setting describes.

## [1.4.4] - 2026-10-03

### Fixed
- The admin Docs link now opens the plugin's page on docs.lwplugins.com, in Hungarian for Hungarian admin users.

## [1.4.3] - 2026-09-26

### Changed
- The LW Plugins overview page is now a searchable table showing each LW plugin's status and version, with one-click activation for installed plugins; it always uses the newest version shipped by any active LW plugin.

### Fixed
- LW Site Manager's MCP server now lists this plugin's abilities (they were only reachable through REST).

## [1.4.2] - 2026-09-25

### Fixed
- `Requires at least` raised to WordPress 6.6: the React settings screen needs the `react-jsx-runtime` script that core registers from 6.6, so on older versions the page stayed blank without an error (verified on 6.5 and 6.6)

## [1.4.1] - 2026-09-25

### Fixed
- Notices from themes and other plugins (for example a theme's purchase-code or recommended-plugins notice) could show on the LW Disable screen. They are now kept off every LW Plugins screen, whatever their markup.

## [1.4.0] - 2026-09-24

### Added
- New settings screen built with WordPress components: side navigation for the five sections, a top bar with Save/Discard and a Cmd/Ctrl+S shortcut, loading skeletons and a mobile layout. Only the switches you changed are saved.
- Admin REST API under `lw-disable/v1/admin/settings` for users with `manage_options`.
- Hungarian translation of the new interface and of strings that were never translated (JavaScript translation file shipped in `languages/`).

### Changed
- The classic settings form, its stylesheet and script were removed.

## [1.3.8] - 2026-09-06

### Fixed
- The release package and the Composer/Packagist dist no longer ship tests, docs or development configuration (`.gitattributes` export-ignore plus unified release excludes). A hosting malware scanner had flagged a unit-test fixture on a customer site

## [1.3.7] - 2026-08-20

### Changed
- Tested up to WordPress 7.1.

## [1.3.6] - 2026-07-18

### Changed
- Development quality gates: added **PHPStan level 5** and a **PHPUnit test suite** (Options characterization), both now enforced in CI alongside PHPCS; minimum PHP raised to **8.2**. Bumped `actions/checkout` to v7 and `actions/cache` to v6 (PRs #5, #6). No functional changes.

## [1.3.5] - 2026-03-22

### Added
- LW Site Manager integration - disable abilities for AI agents
- `lw-disable/get-options` ability - get disabled features
- `lw-disable/set-options` ability - toggle features on/off

## [1.3.4]

### Fixed
- Smarter autoloader fallback - supports root Composer dependency installs

## [1.3.3]

### Fixed
- Graceful error when autoloader is missing (admin notice instead of fatal error)

## [1.3.2]

### Added
- Disable admin email notification on new user registration

## [1.3.1]

### Fixed
- Minor fix

## [1.3.0]

### Added
- Hash-based tab navigation on settings page
- New ban icon
- Updated ParentPage with SVG icon support from registry

### Changed
- Moved save handler to `admin_init` for proper redirect

## [1.2.9]

### Fixed
- Minor fix

## [1.2.8]

### Fixed
- Minor fix

## [1.2.7]

### Changed
- Removed commands feature (causes core issues from WordPress 6.9+)

## [1.2.6]

### Fixed
- Admin notice isolation for notices relocated by WordPress core JS

## [1.2.5]

### Changed
- Isolate third-party admin notices on LW plugin pages

## [1.2.4]

### Added
- Fresh POT file and Hungarian (hu_HU) translation

## [1.2.3]

### Added
- Tabbed settings UI with vertical sidebar navigation
- Active tab preserved after save
- Success notice after settings save

## [1.2.2]

### Added
- Central plugin registry from GitHub JSON
- Release workflow for automatic GitHub releases

## [1.2.0]

### Added
- WP-CLI support
- Commands: `list`, `enable`, `disable`, `enable-all`, `disable-all`

## [1.1.0]

### Added
- 14 new disable features
- Performance: emojis, embeds, heartbeat, block library CSS
- Security: XML-RPC, REST API restriction, app passwords, generator meta
- Head Cleanup: shortlink, RSD, WLW manifest, version strings, adjacent posts
- Content: RSS feeds
- Sectioned settings UI

## [1.0.0]

### Added
- Initial release
- Disable comments feature
- Disable commands feature
