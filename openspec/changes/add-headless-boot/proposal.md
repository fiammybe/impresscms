## Why

ImpressCMS Slingshot (`fiammybe/slingshot`) gives AI coding agents a local MCP server that answers questions about an installed development site: its modules, its database schema, its last errors. To do that it boots the site from the command line, once per tool call. A spike showed that this works without changing the core, but only through workarounds that depend on internals:

- The core prints its warnings and its HTML error pages to STDOUT, which corrupts the MCP JSON-RPC stream. The caller has to capture every output buffer.
- A boot that fails (no autoloader, trust path not writable, database unreachable) calls `exit()` with status 0, so the caller cannot tell success from failure without a shutdown guard.
- `include/common.php` starts a session and writes a session row, which a headless process does not want.
- `$_SERVER` has to be faked from `XOOPS_URL`, or the core reads keys that do not exist.
- The core's exception handler shows uncaught exceptions on the page only and never writes them to PHP's error log, so the error a developer just hit cannot be read back from any log.
- `icms_member_user_Object::isAdmin()` keeps its result in a static buffer shared by every user object, keyed by module only. After switching the acting user, it returns the answer for the previous user. This is also a bug for web requests that check more than one user, such as admin user lists.

A small, supported headless mode in the core turns these workarounds into a contract, so that Slingshot and other CLI tools (cron scripts, tests) do not break when the core's internals change.

The core also has to stay installable on PHP 7.4, while Slingshot itself requires PHP 8.3. This change records how both fit together.

## What Changes

- A headless boot mode, switched on by defining the constant `ICMS_HEADLESS` before including `mainfile.php` from the PHP CLI. In that mode the core:
  - fills missing `$_SERVER` keys from `XOOPS_URL`,
  - does not start a session or write a session row,
  - never redirects and never prints HTML: core messages go to STDERR as plain text,
  - ends a failed boot with a non-zero exit status and one plain-text line on STDERR,
  - keeps the legacy database layer's write protection on (`XOOPS_DB_PROXY`), unless the caller defines `ICMS_HEADLESS_WRITE`.
- Fatal core errors (`E_USER_ERROR` through `icms_core_Logger`, and the boot `die()` calls in `include/common.php`) exit with status 1 in every mode. The visible output of a web request does not change.
- `isAdmin()` keys its buffer by user id and module id.
- `icms_core_Logger` also writes uncaught exceptions and `E_USER_ERROR` to PHP's error log. Today they only appear inline on the page (or nowhere, without debug mode), so a tool reading the logs cannot find them.
- The PHP version policy for development tooling: the core's `htdocs/composer.json` keeps `"php": ">=7.4 <8.5"` and the platform pin `7.4.33`, and does not list Slingshot. A developer adds Slingshot to a local site only, with a documented sequence of Composer commands that is never committed.
- `.gitignore` lists the local Slingshot files (`slingshot.json`, `.mcp.json`, `.vscode/mcp.json`), which contain machine-specific paths.

Non-goals: Slingshot itself (separate repository), a CLI framework or console commands in the core, remote or production access, and a durable error log (that is `feat/durable-event-log`, which Slingshot reads when it is present).

## Capabilities

### New Capabilities
- `headless-boot`: booting an installed site from the PHP CLI without output on STDOUT, without a session, with a reliable exit status, and with the acting user under the caller's control.

### Modified Capabilities
<!-- None: no existing specs in this repository. -->

## Impact

- `htdocs/include/common.php`, `htdocs/libraries/icms.php`, `htdocs/libraries/Icms/Core/Session.php`, `htdocs/libraries/Icms/Core/Logger.php`, `htdocs/libraries/Icms/Member/User/Entity.php`, `htdocs/libraries/Icms/Db/Factory.php`.
- `mainfile.php` and the installer's template `htdocs/install/templates/mainfile.dist.php` need no change: headless mode is read in `include/common.php`, so it also works on sites installed before this change.
- `.gitignore`, and a short developer note in `docs/slingshot.md`.
- No change to the runtime behaviour of web requests, apart from the exit status of fatal errors and the corrected `isAdmin()` result.
