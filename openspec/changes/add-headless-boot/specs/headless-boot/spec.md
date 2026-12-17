## Purpose

Lets a command-line tool, such as ImpressCMS Slingshot, a cron script or a test, boot an installed ImpressCMS site and use its API without HTML output, without a session, with a reliable exit status and with the acting user under the caller's control.

## ADDED Requirements

### Requirement: Headless mode switch
The core SHALL enter headless mode when the constant `ICMS_HEADLESS` is defined with the value `true` before `mainfile.php` is included and `PHP_SAPI` is `cli`. When `PHP_SAPI` is not `cli`, the constant SHALL have no effect. Headless mode SHALL work on sites installed before this change, without a change to their `mainfile.php`.

#### Scenario: CLI boot
- **WHEN** a PHP CLI script defines `ICMS_HEADLESS` as `true` and includes the `mainfile.php` of an installed site
- **THEN** the core boots in headless mode and the script can use `icms::handler()` and `icms::$db`

#### Scenario: Constant defined in a web request
- **WHEN** code running under a web server SAPI defines `ICMS_HEADLESS` before including `mainfile.php`
- **THEN** the request boots exactly as a normal web request

#### Scenario: Site installed before the change
- **WHEN** the core is updated on a site whose `mainfile.php` was written by an older installer
- **THEN** headless mode works on that site

### Requirement: Clean standard output
In headless mode the core SHALL NOT write to STDOUT during boot. Error messages, warnings and notices raised by the core SHALL be written to STDERR as plain text without HTML markup.

#### Scenario: Warning during boot
- **WHEN** the core raises a PHP warning while booting in headless mode
- **THEN** the warning appears on STDERR and STDOUT stays empty

#### Scenario: Fatal core error
- **WHEN** the core raises `E_USER_ERROR` in headless mode
- **THEN** the message and backtrace appear on STDERR as plain text, without HTML tags

### Requirement: Exit status of fatal errors
A fatal error raised by the core SHALL end the process with exit status 1, in headless mode and in web requests alike. This SHALL cover `E_USER_ERROR` handled by `icms_core_Logger`, a missing Composer autoloader, a trust path that is not writable, and a database that cannot be reached. The output of a web request SHALL stay as it is today.

#### Scenario: Database unreachable from the CLI
- **WHEN** a headless boot cannot connect to the database
- **THEN** the process exits with status 1 and STDERR contains one line naming the database error

#### Scenario: Database unreachable on the web
- **WHEN** a web request cannot connect to the database
- **THEN** the visitor sees the same error page as before this change

### Requirement: Errors reach the PHP error log
When `icms_core_Logger` handles an uncaught exception or an `E_USER_ERROR`, it SHALL also write the message, file, line and stack trace to PHP's error log with `error_log()`, in every mode, so that tools reading the log (such as Slingshot's `last_error`) see errors that the page only shows inline or hides. When the durable event log (`ICMS_LOG_FILE`) is available, it MAY write there instead.

#### Scenario: Uncaught exception on a page
- **WHEN** a page that includes `mainfile.php` throws an exception that nothing catches
- **THEN** the PHP error log contains the exception message and its stack trace, and the page output is the same as before this change

### Requirement: No session in headless mode
In headless mode the core SHALL NOT start a PHP session and SHALL NOT read, write or delete rows in the session table. `$_SESSION` SHALL be an empty array, `icms::$session` SHALL be `null` and `icms::$user` SHALL be `null` after boot.

#### Scenario: Session table untouched
- **WHEN** a headless boot runs and ends
- **THEN** the session table has the same rows as before it ran

### Requirement: Request environment defaults
In headless mode the core SHALL set every missing key of `HTTP_HOST`, `SERVER_NAME`, `HTTPS`, `REQUEST_METHOD`, `REQUEST_URI`, `SCRIPT_NAME`, `QUERY_STRING` and `REMOTE_ADDR` in `$_SERVER`, deriving host, scheme and base path from `XOOPS_URL`. `REQUEST_METHOD` SHALL default to `GET` and `REMOTE_ADDR` to `127.0.0.1`. Keys set by the caller SHALL be kept.

#### Scenario: Bare CLI environment
- **WHEN** a headless boot runs with none of these keys in `$_SERVER`
- **THEN** the core raises no notice about a missing `$_SERVER` key, and `$_SERVER['HTTP_HOST']` matches the host in `XOOPS_URL`

### Requirement: Write protection by default
In headless mode the legacy database layer SHALL refuse write queries that are not forced, as it does for GET requests, unless the caller defined `ICMS_HEADLESS_WRITE` as `true` before including `mainfile.php`.

#### Scenario: Unforced write
- **WHEN** headless code calls `query()` on the legacy database layer with an `UPDATE` statement and `ICMS_HEADLESS_WRITE` is not defined
- **THEN** the statement is not executed

### Requirement: Setting the acting user
The kernel class SHALL provide `icms::setUser($user)`, which accepts a user object or `null` and sets `icms::$user` and the legacy globals `$icmsUser`, `$xoopsUser`, `$icmsUserIsAdmin` and `$xoopsUserIsAdmin` consistently. It SHALL NOT start or change a session.

#### Scenario: Switch to an admin
- **WHEN** headless code calls `icms::setUser()` with a member of the webmasters group
- **THEN** `icms::$user` is that user and `$icmsUserIsAdmin` is `true`

#### Scenario: Back to anonymous
- **WHEN** headless code calls `icms::setUser(null)`
- **THEN** `icms::$user` is `null`, `$icmsUser` is an empty string and `$icmsUserIsAdmin` is `false`

### Requirement: Admin check per user
`isAdmin()` on a user object SHALL return the result for that user's groups, also when another user object was checked earlier in the same process. Results for a user object without a user id SHALL NOT be cached.

#### Scenario: Two users in one process
- **WHEN** `isAdmin(1)` is called on an admin user and then on a registered user without admin rights
- **THEN** the first call returns `true` and the second returns `false`

### Requirement: PHP version of the core and of development tools
The core's `htdocs/composer.json` SHALL keep a PHP requirement that includes PHP 7.4 and SHALL NOT list development tools that require a newer PHP version. Local files that development tools write with machine-specific paths (`slingshot.json`, `.mcp.json`, `.vscode/mcp.json`) SHALL be listed in `.gitignore`. The repository SHALL document how to add ImpressCMS Slingshot to a local development site without committing the change.

#### Scenario: Installing from the repository on PHP 7.4
- **WHEN** a developer runs `composer install` in `htdocs/` on PHP 7.4
- **THEN** the install succeeds without Slingshot or any dependency that requires a newer PHP version

#### Scenario: Slingshot added locally
- **WHEN** a developer follows `docs/slingshot.md` on a site running PHP 8.3
- **THEN** Slingshot is installed into that site's vendor directory, and `git status` shows only `htdocs/composer.json` and `htdocs/composer.lock` as changed, which the document says not to commit
