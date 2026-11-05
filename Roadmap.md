Issues and pull requests are tracked on GitHub: https://github.com/Z-Hub/Z-Push/issues and https://github.com/Z-Hub/Z-Push/pulls.

# Versions

## 2.7 - stable

The current stable series, maintained in the [`release/2.7`](https://github.com/Z-Hub/Z-Push/tree/release/2.7) branch. It gets bug fixes and security fixes. It requires PHP 7.4 or later. See [Releases](https://github.com/Z-Hub/Z-Push/wiki/Releases) and the [Changelog](https://github.com/Z-Hub/Z-Push/wiki/Changelog).

## develop - next major release

New features go into the [`develop`](https://github.com/Z-Hub/Z-Push/tree/develop) branch first. These are already in `develop` and not in 2.7 (see the [Changelog](https://github.com/Z-Hub/Z-Push/wiki/Changelog#develop-not-in-27)):

* ActiveSync 16.0 and 16.1 support
* IMAP IDLE for near-instant push with the IMAP backend (`IMAP_USE_IDLE`)
* Path filters for discovered CalDAV calendars and CardDAV address books
* z-push-top colour modes and start-up arguments

Planned:

* PHP 8.3 as the minimum version for the next major release (2.8).
* An IMAP backend that works without PHP's `imap` extension, which is no longer part of PHP from 8.4.

# Earlier roadmap (Kopano)

The roadmap kept by Kopano up to 2.6 is in the [Internet Archive](https://web.archive.org/web/2023*/https://kb.kopano.io/display/ZP/Roadmap). Its 3.0 plans included ActiveSync 16.0 and 16.1 support (now in `develop`), refactoring `zpushdefs.php` and `mapiprovider.php`, a PHP 7.0 minimum (2.7 requires 7.4) and fewer static function calls.
