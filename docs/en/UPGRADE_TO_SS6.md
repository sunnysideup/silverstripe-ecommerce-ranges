# Upgrading to Silverstripe CMS 6

## Requirements

### ⚠️ BREAKING CHANGE: Dependency constraint

- Require `silverstripe/recipe-core` `^6.0`. Support for `^4.0 || ^5.0` is dropped.

**🚨 CRITICAL REVIEW REQUIRED: `composer.json` does not require `sunnysideup/ecommerce` (or `sunnysideup/migrate-data`), although the code depends on them. Add SS6-compatible constraints for both, otherwise installs may resolve to incompatible versions or fail.**

## Class changes

### ⚠️ BREAKING CHANGE: `RangeProduct` is now namespaced

- `RangeProduct` moved from the global namespace to `Sunnysideup\EcommerceRanges\Extensions\RangeProduct` (matches the PSR-4 autoload).
- Replace every reference to `RangeProduct` in your project (YAML `extensions:` config, PHP, templates, `$has_one` / relation targets, stored class names) with the fully qualified name.
- Run `dev/build?flush=1` afterwards.

**🚨 CRITICAL REVIEW REQUIRED: Existing database rows that store the old class name `RangeProduct` (e.g. in versioning or polymorphic columns) are not migrated. Check for these and update them manually.**

### ⚠️ BREAKING CHANGE: Base class changed from `DataExtension` to `Extension`

- `RangeProduct` now extends `SilverStripe\Core\Extension` instead of `SilverStripe\ORM\DataExtension`.

**🚨 CRITICAL REVIEW REQUIRED: `DataExtension` still exists in SS6 (`SilverStripe\ORM\DataExtension`). If `RangeProduct` declares `$db`, `$has_one`, `$has_many`, `$many_many`, `$indexes`, or similar, it must remain a `DataExtension`. A plain `Extension` ignores these. Verify the fields are still created on `Product` after `dev/build`. Revert to `DataExtension` if so.**

**🚨 CRITICAL REVIEW REQUIRED: Moving the class into a namespace means any class referenced in the file without a `use` statement is now resolved against the new namespace. Check the whole file for unimported global classes (e.g. `StringAPI`, `Config`, `DB`, helper classes).**

### `ArrayList` namespace

- Replace `SilverStripe\ORM\ArrayList` with `SilverStripe\Model\List\ArrayList`.

## Removed PHP features

### `create_function()` removed

- `StringAPI::longest_common_substring()` used `create_function()` (removed in PHP 8) with invalid code (`bool $b` inside the comparison). It is now a closure.
- Behaviour fix: the comparison is now valid. Results of the sort can differ from the previous (broken) logic. Re-test any output that relies on it.
- Replace any `create_function()` calls in your own code with closures.

## Configuration

**🚨 CRITICAL REVIEW REQUIRED: `_config/config.yml` does not register `RangeProduct` as an extension on `Product`. Add it using the new namespaced class name, or confirm your project does this.**

**🚨 CRITICAL REVIEW REQUIRED: The first block in `_config/config.yml` has no `Name:` header. Add one and verify that the config loads.**

```yaml
Sunnysideup\Ecommerce\Pages\Product:
  extensions:
    - Sunnysideup\EcommerceRanges\Extensions\RangeProduct
```

## Tooling

- `.agents/` is now git-ignored. No action required.
