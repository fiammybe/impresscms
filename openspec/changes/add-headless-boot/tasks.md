## 1. Fatal errors and exit status

- [ ] 1.1 `icms_core_Logger::handleError()`: end the `E_USER_ERROR` branch with `exit(1)`; in headless mode write the message and backtrace as plain text to STDERR
- [ ] 1.2 `include/common.php`: give the "autoloader not found" and "trust path not writable" exits status 1; in headless mode print the message without HTML to STDERR
- [ ] 1.3 `icms_core_Logger::handleException()` and the `E_USER_ERROR` branch: write message, file, line and trace with `error_log()` before rendering
- [ ] 1.4 Check that the web output of these errors is byte-for-byte unchanged

## 2. Headless mode

- [ ] 2.1 Add a helper `icms::isHeadless()` (true only when `ICMS_HEADLESS === true` and `PHP_SAPI === 'cli'`)
- [ ] 2.2 At the top of `include/common.php`, in headless mode: set `display_errors` to `stderr` and fill missing `$_SERVER` keys from `XOOPS_URL`
- [ ] 2.3 Keep the GET write protection, and skip `XOOPS_DB_PROXY` only when `ICMS_HEADLESS_WRITE === true`
- [ ] 2.4 `icms::boot()`: do not start the session service in headless mode; leave `icms::$session` and `icms::$user` `null` and `$_SESSION` an empty array
- [ ] 2.5 Make sure no core output buffer or theme rendering starts in headless mode

## 3. Acting user

- [ ] 3.1 Add `icms::setUser(?icms_member_user_Object $user)` that sets `icms::$user` and the four legacy globals
- [ ] 3.2 Key the `isAdmin()` buffer by user id and module id, and skip it for users without a user id

## 4. Tests

- [ ] 4.1 CLI test script that boots a test site headless and asserts: empty STDOUT, no new session rows, exit status 0
- [ ] 4.2 Same script with the database stopped: exit status 1, one line on STDERR
- [ ] 4.3 Run the system module's admin pages and the front page through `php -S` after the change and compare with before (no new warnings in the server log); search for code that assumes `icms::$session` is set
- [ ] 4.4 Unit test for `isAdmin()` with two users in one process
- [ ] 4.5 Run the existing test suite on PHP 7.4 and 8.4

## 5. PHP version and documentation

- [ ] 5.1 Add `slingshot.json`, `.mcp.json` and `.vscode/mcp.json` to `.gitignore`
- [ ] 5.2 Write `docs/slingshot.md`: the three Composer commands, why they are not committed, and `slingshot install`
- [ ] 5.3 Release note: fatal errors now exit with status 1; headless mode and `icms::setUser()` are new
