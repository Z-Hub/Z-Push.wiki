Issues and pull requests are tracked on GitHub: https://github.com/Z-Hub/Z-Push/issues and https://github.com/Z-Hub/Z-Push/pulls.

# Versions

## 2.8 - stable

The current stable series, released from the [`develop`](https://github.com/Z-Hub/Z-Push/tree/develop) branch. It requires PHP 8.3 or later. New in 2.8 (see the [Changelog](https://github.com/Z-Hub/Z-Push/wiki/Changelog#280)):

* ActiveSync 16.0 and 16.1 support
* IMAP IDLE for near-instant push with the IMAP backend (`IMAP_USE_IDLE`)
* The IMAP backend works without PHP's `imap` extension, which is no longer part of PHP from 8.4, using the bundled php-imap2
* Path filters for discovered CalDAV calendars and CardDAV address books
* z-push-top colour modes and start-up arguments

## 2.7 - security fixes only

Maintained in the [`release/2.7`](https://github.com/Z-Hub/Z-Push/tree/release/2.7) branch. It receives security fixes only. It requires PHP 7.4 or later. See [Releases](https://github.com/Z-Hub/Z-Push/wiki/Releases) and the [Changelog](https://github.com/Z-Hub/Z-Push/wiki/Changelog).

# Planned

* Removal of Kopano backend
* PHP 9 deprecation cleanup

# Earlier roadmap (Kopano)

The roadmap kept by Kopano up to 2.6 is in the [Internet Archive](https://web.archive.org/web/2023*/https://kb.kopano.io/display/ZP/Roadmap). Its 3.0 plans included ActiveSync 16.0 and 16.1 support (in 2.8), refactoring `zpushdefs.php` and `mapiprovider.php`, a PHP 7.0 minimum (2.7 requires 7.4) and fewer static function calls.