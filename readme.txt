=== LW Disable ===
Contributors: lwplugins
Tags: disable, performance, security
Requires at least: 6.6
Tested up to: 7.2
Stable tag: 1.4.6
Requires PHP: 8.2
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Disable WordPress features: comments, emojis, embeds, and more.

== Description ==

Lightweight plugin to disable WordPress features you don't need.

= General =

* Disable comments completely
* Disable admin email notification on new user registration

= Performance =

* Disable WordPress emoji scripts and styles
* Disable oEmbed discovery and scripts
* Disable WordPress heartbeat API
* Disable Gutenberg block CSS on frontend

= Security =

* Disable XML-RPC protocol
* Restrict REST API to logged-in users
* Disable application passwords
* Remove WordPress version meta tag

= Head Cleanup =

* Remove shortlink from head
* Remove Really Simple Discovery (RSD) link
* Remove Windows Live Writer manifest link
* Remove ?ver= query strings from assets
* Remove prev/next post links from head

= Content =

* Disable RSS feeds completely

Part of [LW Plugins](https://lwplugins.com) - lightweight WordPress plugins.

== Installation ==

1. Upload to `/wp-content/plugins/lw-disable/`
2. Activate the plugin
3. Go to LW Plugins → Disable

Or: `composer require lwplugins/lw-disable`

== WP-CLI ==

Manage features via command line.

= List all features =

`wp lw-disable list`

Shows a table with all features and their current status (enabled/disabled).

= Enable a feature =

`wp lw-disable enable <feature>`

Examples:
`wp lw-disable enable emojis`
`wp lw-disable enable comments`
`wp lw-disable enable xmlrpc`

= Disable a feature =

`wp lw-disable disable <feature>`

Examples:
`wp lw-disable disable emojis`
`wp lw-disable disable heartbeat`

= Enable all features =

`wp lw-disable enable-all`

Enables all disable features at once.

= Disable all features =

`wp lw-disable disable-all`

Disables all features (restores WordPress defaults).

= Available features =

* comments - Comments system
* admin_new_user_email - New user admin email
* emojis - Emoji scripts/styles
* embeds - oEmbed system
* heartbeat - Heartbeat API
* block_library - Gutenberg CSS
* xmlrpc - XML-RPC protocol
* rest_api - REST API restriction
* application_passwords - App passwords
* generator - Version meta tag
* shortlink - Shortlink header
* rsd_link - RSD link
* wlw_manifest - WLW manifest
* version_strings - Asset version strings
* adjacent_posts - Adjacent post links
* feeds - RSS feeds

== Changelog ==

= 1.4.6 =
* Update: Tested up to WordPress 7.2.
* Update: Development dependencies updated for open security advisories (build tooling only; the plugin code is unchanged).

= 1.4.5 =
* Fix: With "Disable XML-RPC" on, no XML-RPC method is offered any more, so the whole protocol is switched off as the setting describes.

= 1.4.4 =
* Fix: The admin Docs link now opens the plugin's page on docs.lwplugins.com, in Hungarian for Hungarian admin users.

= 1.4.3 =
* Change: the LW Plugins overview page is now a searchable table showing each LW plugin's status and version, with one-click activation for installed plugins; it always uses the newest version shipped by any active LW plugin.
* Fix: LW Site Manager's MCP server now lists this plugin's abilities (they were only reachable through REST).

= 1.4.2 =
* Fix: "Requires at least" raised to WordPress 6.6 - the React settings screen needs the react-jsx-runtime script core registers from 6.6; on older versions the page stayed blank.

= 1.4.1 =
* Fix: Notices from themes and other plugins (for example a theme's purchase-code or recommended-plugins notice) could show on the LW Disable screen. They are now kept off every LW Plugins screen, whatever their markup.

= 1.4.0 =
* New: settings screen built with WordPress components: side navigation for the five sections, a top bar with Save/Discard and a Cmd/Ctrl+S shortcut, loading skeletons and a mobile layout. Only the switches you changed are saved.
* New: admin REST API under lw-disable/v1/admin/settings for users with manage_options.
* New: Hungarian translation of the new interface and of strings that were never translated (JavaScript translation file shipped in languages/).
* Change: the classic settings form, its stylesheet and script were removed.

= 1.3.8 =
* Fix: the release package and Composer dist no longer ship tests, docs or development configuration

= 1.3.7 =
* Update: Tested up to WordPress 7.1.

= 1.3.6 =
* Update: Added PHPStan level 5 and a PHPUnit test suite to CI; minimum PHP raised to 8.2. No functional changes.

= 1.3.5 =
* New: LW Site Manager integration - disable abilities for AI agents
* New: lw-disable/get-options - get disabled features
* New: lw-disable/set-options - toggle features on/off

= 1.3.4 =
* Fix: Smarter autoloader fallback - supports root Composer dependency installs

= 1.3.3 =
* Fix: Graceful error when autoloader is missing (admin notice instead of fatal error)

= 1.3.2 =
* Added: Disable admin email notification on new user registration (#1)

= 1.3.1 =
* Minor fix

= 1.3.0 =
* Hash-based tab navigation on settings page
* Moved save handler to admin_init for proper redirect
* New ban icon
* Updated ParentPage with SVG icon support from registry

= 1.2.9 =
* Minor fix

= 1.2.8 =
* Minor fix

= 1.2.7 =
* Remove commands feature (causes core issues from WordPress 6.9+)

= 1.2.6 =
* Fix admin notice isolation for notices relocated by WordPress core JS

= 1.2.5 =
* Isolate third-party admin notices on LW plugin pages

= 1.2.4 =
* Add fresh POT file and Hungarian (hu_HU) translation

= 1.2.3 =
* New: Tabbed settings UI with vertical sidebar navigation
* New: Active tab preserved after save
* New: Success notice after settings save

= 1.2.2 =
* New: Central plugin registry from GitHub JSON
* New: Release workflow for automatic GitHub releases

= 1.2.0 =
* Add WP-CLI support
* Commands: list, enable, disable, enable-all, disable-all

= 1.1.0 =
* Add 14 new disable features
* Performance: emojis, embeds, heartbeat, block library CSS
* Security: XML-RPC, REST API restriction, app passwords, generator meta
* Head Cleanup: shortlink, RSD, WLW manifest, version strings, adjacent posts
* Content: RSS feeds
* Sectioned settings UI

= 1.0.0 =
* Initial release
* Disable comments feature
* Disable commands feature
