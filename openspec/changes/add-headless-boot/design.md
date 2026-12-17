## Context

See proposal.md for the motivation. Facts from the headless boot spike (December 2026, against an installed 2.1 development site, PHP 8.3, MariaDB):

- Including `mainfile.php` from the CLI boots the site in about 20 ms when `$_SERVER` has `HTTP_HOST`, `REQUEST_METHOD`, `REQUEST_URI`, `SCRIPT_NAME`, `QUERY_STRING` and `REMOTE_ADDR`.
- `include/common.php` `die()`s with an HTML page when the autoloader is missing or the trust path is not writable. `icms_core_Logger::handleError()` echoes an HTML page and calls `exit()` for `E_USER_ERROR`, which `icms_db_Factory` raises when the database is unreachable. All of these end with exit status 0.
- The session service calls `session_start()` during `icms::boot()`. The spike dropped it again with `session_abort()`, so no row was written, but the start itself already sends headers and reads cookies.
- `GET` requests define `XOOPS_DB_PROXY`, and the legacy database layer then refuses writes without `force`. The spike relied on this as a safety net for read-only tools.
- `isAdmin()` uses `static $buffer` keyed by module id only. The spike worked around it by setting `$icmsUserIsAdmin` itself and calling `icms_member_groupperm_Handler::checkRight()` directly.

Slingshot runs one PHP worker process per MCP tool call, so state never leaks between calls. Within one call it may switch the acting user (the `as_user` and `as_groups` parameters).

## Goals / Non-Goals

**Goals:**
- A boot contract that a CLI caller can rely on across core versions: clean STDOUT, a meaningful exit status, no session, the same safety defaults as a GET request.
- No behaviour change for web requests, apart from fixing the exit status and `isAdmin()`.
- The core stays on PHP 7.4.

**Non-Goals:**
- A console application or command registry in the core.
- Making write operations safe from the CLI. The headless mode keeps the GET-style write protection and leaves opting out to the caller.
- Running against remote or production sites.

## Decisions

### 1. One constant, read in `include/common.php`
The caller defines `ICMS_HEADLESS` (value `true`) and then includes `mainfile.php`. Every check lives in `include/common.php` and the classes it calls, not in `mainfile.php`, because `mainfile.php` is generated per site by the installer and is never updated afterwards. Sites installed before this change therefore get headless mode with the core update alone. The constant is only honoured when `PHP_SAPI === 'cli'`, so a web request cannot switch it on.
*Alternatives:* a separate entry file such as `include/headless.php` (a second boot path that drifts from `common.php`); an environment variable (can leak into web server processes).

### 2. Output: STDERR, plain text, nothing on STDOUT
In headless mode `display_errors` is set to `stderr`, the boot `die()` calls write their message without HTML to STDERR, and the logger's `E_USER_ERROR` branch writes `_CORE_PAGENOTDISPLAYED` and the backtrace as plain text to STDERR. The core does not start its own output buffers for theme rendering in this mode. STDOUT stays reserved for the caller.

### 3. Exit status 1 for fatal errors, in every mode
`exit()` without a status in `Logger::handleError()` and `die(<html>)` in `include/common.php` become an output followed by `exit(1)`. Web servers ignore the status of a PHP request, so web visitors see no difference, while CLI callers, cron jobs and tests can finally detect the failure. Headless mode does not need its own rule for this.

### 4. No session in headless mode
`icms::boot()` does not start the session service when headless. `icms::$session` stays `null`, `$_SESSION` is an empty array, and `icms::$user` starts as `null` (no user). Code that writes to `$_SESSION` keeps working, the data is simply not stored. The caller sets the acting user itself (decision 6).

### 5. `$_SERVER` defaults and write protection
Missing keys are filled from `XOOPS_URL` (`HTTP_HOST`, `SERVER_NAME`, `HTTPS`), with `REQUEST_METHOD=GET`, `REQUEST_URI` and `SCRIPT_NAME` set to the site's base path plus `/headless`, `QUERY_STRING` empty and `REMOTE_ADDR` `127.0.0.1`. Keys the caller already set are kept. Because the method is `GET`, `XOOPS_DB_PROXY` is defined as for any GET request and the legacy layer refuses writes without `force`. A caller that needs writes defines `ICMS_HEADLESS_WRITE` before the include; the core then does not define `XOOPS_DB_PROXY`. Slingshot's MVP never defines it.

### 6. Acting user: the core gives a setter, the caller decides
`icms::setUser(?icms_member_user_Object $user)` sets `icms::$user` and the legacy globals (`$icmsUser`, `$xoopsUser`, `$icmsUserIsAdmin`, `$xoopsUserIsAdmin`) consistently. It is a public static method on the existing kernel class, usable from the web too (for example by login code), so it is not tied to headless mode. Together with the `isAdmin()` fix, permission checks after a switch are correct without caller workarounds.

### 7. `isAdmin()` keyed by user and module
The static buffer becomes `$buffer[$uid][$module_id]`. An unsaved user object (uid 0, groups set by the caller) is not buffered, because its groups can change.

### 8. Uncaught exceptions also go to PHP's error log
`Logger::handleException()` and the `E_USER_ERROR` branch call `error_log()` with the message, location and trace, before they render anything. Slingshot's MVP tested this gap: a `RuntimeException` thrown on a page that includes `mainfile.php` answered HTTP 200 with the error inline and left no line in the dev-server log, while the same exception in a plain PHP file did. The durable event log (`feat/durable-event-log`) is the long-term home for these entries; `error_log()` is the small fix that works on every site today.

### 9. PHP versions: the core pins 7.4, Slingshot is added locally
The core keeps `"php": ">=7.4 <8.5"` and the platform pin `7.4.33` in `htdocs/composer.json`, so `composer install` from the repository resolves the same dependencies as today. Slingshot requires PHP 8.3 and is installed on a development site only:

```
composer config platform.php 8.3.0
composer require --dev --no-update impresscms/slingshot
composer update impresscms/slingshot --with-dependencies
```

On an installed site `htdocs/composer.json` already points `vendor-dir` to the trust path (installer step `movevendor`), so the package ends up in `<trust>/vendor`. These three changes to `htdocs/composer.json` and `composer.lock` are local and must not be committed. `docs/slingshot.md` explains this, and `.gitignore` lists the files Slingshot writes with local paths.
*Alternatives:* `require-dev` in the core (forces 8.3 for every developer, and with the platform pin it cannot even resolve); a global Composer install of Slingshot (works, and stays possible, but then the version is not tied to the project).

## Risks / Trade-offs

- [Code outside the core echoes during boot, for example a preload in a module] → Headless mode cannot stop a module from writing to STDOUT. Slingshot keeps its own output buffer as a second line of defence.
- [Headless mode is used on a production server] → It only works from the CLI, keeps write protection on and starts no session. Slingshot's MVP refuses sites whose `XOOPS_URL` host is not local.
- [Exit status change breaks a script that expects 0] → Unlikely: those scripts had no way to detect failure before. Mention it in the release notes.
- [`icms::setUser()` used from web code skips the session] → It only changes the request's user. Documented as such.

## Migration Plan

All changes are additive or bug fixes, so they can also be backported to 2.0.x. Slingshot detects headless support by checking `method_exists('icms', 'setUser')` after the include, and falls back to its spike workarounds on older cores.

## Open Questions

- Does any core code path rely on `icms::$session` being set, so that it needs a null check in headless mode? To be found in tests (task 4.3).
