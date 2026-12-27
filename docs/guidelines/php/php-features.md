---
topic: php-features
status: proposed
since: 2.0
summary: Write PSR-12 code that runs without deprecation notices on PHP 7.4 to 8.4, using no syntax newer than PHP 7.4.
applies_to:
  - "**/*.php"
---

## Rule
New and changed code must run on every PHP version from 7.4 to 8.4 without errors or deprecation notices, so it uses no syntax or functions newer than PHP 7.4. Follow PSR-12 for formatting.

## Do / Don't
- ✓ PHP 7.4 features: typed properties, return types including `void`, arrow functions `fn ($x) => $x * 2`, `??` and `??=`
- ✓ `strpos($haystack, $needle) !== false`
- ✗ PHP 8 syntax: `match`, the nullsafe operator `?->`, named arguments, union types, constructor property promotion, and attributes other than `#[\ReturnTypeWillChange]` on its own line
- ✗ PHP 8 functions without a fallback: `str_contains()`, `str_starts_with()`, `str_ends_with()`

## Why
The supported range is PHP 7.4 to 8.4 (`.github/copilot-instructions.md`). Code that uses a PHP 8 feature fails with a parse error on PHP 7.4, the whole page included, so the newest syntax a contributor's own PHP accepts is not a safe guide.

Current state on this branch (see "Counts in Why sections" in the README): typed properties occur in 12 files, `: void` return types in 7 files, arrow functions in 2 files, and `declare(strict_types=1)` in 2 files. There are no `str_contains()` / `str_starts_with()` calls in the core.

`#[\ReturnTypeWillChange]` (2 files) is the exception among the attributes: PHP 7.4 reads the line as a comment, and from PHP 8.1 on it prevents the deprecation notice for overriding a built-in method without its return type.

Since 2.1 the core library is namespaced: 207 files under `libraries/Icms/` declare an `Icms\…` namespace. `libraries/Autoloader.php` and the map in `libraries/Icms/aliases.php` keep every old `icms_*` name working as an alias. Most code outside the library still uses the old names. A module that uses the new names does not run on ImpressCMS 2.0.

Options for the core team on class names in new code:
1. **New core library classes in the `Icms\` namespace; modules keep the `icms_*` names** as long as they support 2.0.
2. **`Icms\` names everywhere** in code for 2.1 and later, with the `icms_*` names as `legacy-allowed`.
3. **No rule**: both names are fine, which leaves two spellings of every class in new code.

To resolve: the installer still accepts PHP 7.0 (`install/page_modcheck.php` checks `version_compare(phpversion(), '7.0', '>=')`), which contradicts the supported range. `REFACTOR_NOTES.md` names PHP 8.2 as the baseline of the namespace refactoring, while `htdocs/composer.json` requires 7.4 and up. Another open point is when the minimum moves to PHP 8.
