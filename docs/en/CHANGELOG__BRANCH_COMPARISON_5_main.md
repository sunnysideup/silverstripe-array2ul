# Breaking changes: 5 -> main

Compared: `5` (1ce2706) -> `main` (1f4dc47), generated 2026-12-07.

## Summary

The `main` branch requires Silverstripe Framework 6 and Admin 3, so it no longer installs on Silverstripe 5. It also changes the parent class of `ExpandableArrayList` and the escaping of titles in `ExpandableArrayListField`.

## Breaking changes

### PHP

- `Sunnysideup\ArrayToUl\View\ExpandableArrayList` now extends `SilverStripe\Model\ModelData` instead of `SilverStripe\View\ViewableData`, and implements `Stringable`.
  - Custom code that type-hints `ViewableData` for this class, or relies on `ViewableData` behaviour, may break.
  - Fix: type-hint `ModelData` or `Stringable` instead, and check any subclasses.
- `ExpandableArrayList::forTemplate()` now declares a `: string` return type.
  - Subclasses that override it without this return type will cause a fatal error.
  - Fix: add `: string` to the override.
- `ExpandableArrayListField` title output is now HTML-escaped (`htmlspecialchars`) in the `<h2>`.
  - A title that contained HTML markup will now be shown as literal text.
  - Fix: do not put HTML in the title, or override `glueContent()` (unconfirmed whether it is overridable).
- `ExpandableArrayListField::$list` is now `readonly` (it is private).
  - Subclasses cannot reach it. This is unlikely to matter.
- `ExpandableArrayList` constructor properties `$data`, `$startExpanded` and `$emptyLabel` are now promoted constructor properties, and `$depth` is `readonly`.
  - The constructor signature is unchanged. Only subclasses or reflection that depend on these private properties are affected.
- The constructor `$title` parameter in `ExpandableArrayListField` and `ExpandableJsonField` is now an explicit `?string $title = null`.
  - Existing calls keep working. Subclasses that override the constructor may need a matching signature.
- `ExpandableJsonField` no longer imports `LiteralField` or `ExpandableArrayList`. This only matters if other code relied on those imports (unlikely).

### Composer

- `silverstripe/framework` constraint changed from `^5.0` to `^6.0`.
- `silverstripe/admin` constraint changed from `^2.0` to `^3.0`.
- Sites still on Silverstripe 5 cannot install this branch.
  - Fix: upgrade to Silverstripe 6 first, or stay on branch `5`.
- The empty `require-dev` section was removed. This has no impact.
