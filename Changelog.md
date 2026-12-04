Changes in each Z-Push release since 2.7.0, newest first. The full list of commits for a release is on GitHub, e.g. [2.7.7...2.7.8](https://github.com/Z-Hub/Z-Push/compare/2.7.7...2.7.8). The 2.8 series was developed in the `develop` branch from 2.7.3: [2.7.3...2.8.0](https://github.com/Z-Hub/Z-Push/compare/2.7.3...2.8.0). Releases are listed at https://github.com/Z-Hub/Z-Push/releases.

* [2.8.0](#280)
* [2.7.8](#278) · [2.7.7](#277) · [2.7.6](#276) · [2.7.5](#275) · [2.7.4](#274) · [2.7.3](#273) · [2.7.2](#272) · [2.7.1](#271) · [2.7.0](#270)
* [2.6.3 and 2.6.4](#263)

# 2.8.0

Released December 2026. The first release of the 2.8 series. It includes all fixes from 2.7.4 to 2.7.8.

**Before upgrading**

* Z-Push 2.8 requires PHP 8.3 or later.
* PHP's `imap` extension is no longer part of PHP from 8.4. Z-Push bundles php-imap2, which the IMAP backend uses when the extension isn't installed.
* The IMAP backend announces ActiveSync 16.1. Some devices switch to 16.1 on their next sync; others keep their current version until the account is added again.
* The new settings below are optional and default to the existing behaviour, so existing config files keep working.

**New**

* ActiveSync 16.0 and 16.1 support, including the Find command, drafts sync, locations and meeting response changes.
* BackendIMAP: IMAP IDLE (RFC 2177) in ChangesSink for near-instant push, turned on with `IMAP_USE_IDLE` (default off). The IDLE connections follow the transport flags in `IMAP_OPTIONS`, and folders the server closes during a Ping are reopened.
* BackendIMAP: `IMAP_RECEIVED` adds a `Received` header with the device's IP address to sent mail and drafts.
* CalDAV and CardDAV: `CALDAV_PATH_INCLUDE`/`CALDAV_PATH_EXCLUDE` and `CARDDAV_PATH_INCLUDE`/`CARDDAV_PATH_EXCLUDE` filter the discovered calendars and address books.
* `ICONV_OPTION` adds `//TRANSLIT` and/or `//IGNORE` when iconv converts to UTF-8.
* z-push-top: light and dark colour modes, and start-up arguments (`wide`, `dark`, `light`, a number of seconds). See [Tools: z-push-top](https://github.com/Z-Hub/Z-Push/wiki/Tools-%E2%80%90-z-push-top).
* BackendLDAP: `%d` (domain) in `LDAP_USER_DN`.
* BackendIMAP: `IMAP_SMIME_ENCRYPTED_FULL_MESSAGE` (also in 2.7.8).
* php-imap2 bundled for PHP 8.4 and later, and PEAR Mail 2.0.0.

**Fixes**

* BackendIMAP: the INTERNALDATE fallback for messages without a Date header uses the IMAP UID.

# 2.7.8

Released December 2026. The 2.7 series now receives security fixes only.

* Security fix in the IMAP backend ([GHSA-rp38-7qr6-8x6g](https://github.com/Z-Hub/Z-Push/security/advisories/GHSA-rp38-7qr6-8x6g)). Upgrading is recommended.

**New**

* BackendIMAP: `IMAP_SMIME_ENCRYPTED_FULL_MESSAGE` sends encrypted S/MIME messages to the device whole, instead of only their headers (default `false`). iOS 12 and later need it to decrypt messages.

**Fixes**

* Malformed dates no longer break `TimezoneUtil::MakeUTCDate`, and CalDAV skips the reminder and duration when a date can't be parsed.
* MIME decoding: repeated single-instance headers are collapsed, and the last value is kept for repeated content headers.

# 2.7.7

Released October 2026.

* Security fixes. Upgrading is recommended.
* CalDAV and CardDAV verify the DAV server's TLS certificate. `DAV_SSL_VERIFY` in `config.php` sets this: `DAV_SSL_VERIFY_AUTO` (default) verifies it except for a server on localhost, `DAV_SSL_VERIFY_ON` always verifies it, and `DAV_SSL_VERIFY_OFF` doesn't (not recommended).

**Fixes**

* BackendIMAP: messages without a Date header use the IMAP INTERNALDATE.
* CardDAV: `getcontenttype` is requested in sync reports.
* PHP 8: `Streamer::Encode` no longer passes non-strings to `strlen()`, and a `stripos()` null deprecation is fixed.
* Nginx: the autodiscover location matches case-insensitively.
* Man pages and the autodiscover config link to this wiki.

# 2.7.6

Released July 2025.

* BackendIMAP: fix for [CVE-2025-8264](https://nvd.nist.gov/vuln/detail/CVE-2025-8264) (SQL injection in `user_identity` when `IMAP_FROM_SQL_QUERY` is used). Upgrading is recommended if you use the SQL user identity.

# 2.7.5

Released November 2024.

* `z-push-admin -a fixstates` skips backend storage states.
* CardDAV: Radicale address books without a vCard content type work.
* Folder names in the `unicode-1-1-utf-7` charset are read as UTF-7.
* Fix for comparisons of numeric values in sync objects (EGroupware).

# 2.7.4

Released August 2024.

* Outlook 2021: folders are no longer created twice.
* MIME: signed (S/MIME) messages are decoded with the regular multipart code, and a non-string Content-Transfer-Encoding no longer fails on PHP 8.
* Autodiscover reads the version file from the parent directory.

# 2.7.3

Released May 2024.

* Ping tracking: when two Ping requests for the same user start in the same second, only one of them is kept.

# 2.7.2

Released April 2024.

* BackendIMAP: PHP 8 fixes (sync cutoff date, body preference, device type).
* The Z-Push information page links to GitHub for issues and this wiki.

# 2.7.1

Released October 2023.

* Minimum PHP version is 7.4 (`composer.json`).
* PHP 8: `mail()` uses `\r\n` line endings, the deprecated `gmstrftime` is replaced, and an invalid encoding (e.g. `windows-1256`) no longer fails `mb_convert_encoding`.
* z-push-top fixes.

# 2.7.0

Released April 2023. The first release of the community-maintained Z-Push on GitHub.

* PHP 8.0 and 8.1 support.
* SQL state machine: PostgreSQL support.
* 1 year custom sync filter type.
* CalDAV and CardDAV: `%l` (local part of the user name) in the path settings.
* Fixes from the 2.6 series that were not released before, including ZP-1599, ZP-1609, ZP-1611, ZP-1612, ZP-1617, ZP-1621, ZP-1623, ZP-1625, ZP-1626, ZP-1441 and ZP-1645.

# 2.6.4

Released 29-07-2021

[ZP-1619]()	
Wrong organiser email

[ZP-1632]()	
Syntax error in Kopano backend 2.6.3
IMPROVEMENTS	Summary

[ZP-1616]()	
Review PHP-MAPI classes

# 2.6.3

[ZP-1599]()	
Read InstanceId in MeetingResponse

[ZP-1609]()	
Meetingrequest class doesn't set commonstart and commonend properties

[ZP-1611]()	
Content-type usage in z_caldav.php is invalid

[ZP-1612]()	
Invalid return type of GetGALSearchResults() in BackendCardDAV and BackendSearchLDAP

[ZP-1617]()	
The iOS devices send two accept responses

[ZP-1625]()	
Link device to user for POST requests only

IMPROVEMENTS	Summary

[ZP-1522]()	
Option to use local part for the login for caldav and carddav backends

[ZP-1621]()	
BackendCombined error in sprintf()

[ZP-1623]()	
IpcMemcachedProvider: Increase maxWaitCycles value

[ZP-1624]()	
1 year custom sync filter type support