# Breaking changes: 5 -> main

Compared: `5` (1ce2706) -> `main` (0eb3806), generated 2026-12-07.

## Summary

The module now requires Silverstripe framework 6 and admin 3, so it can no longer be installed on Silverstripe 5. A few behaviours of the module's own classes also changed.

## Breaking changes

### PHP

- `Sunnysideup\ArrayToUl\View\ExpandableArrayList` now extends `SilverStripe\Model\ModelData` instead of `ViewableData`, and implements `Stringable`.
  - Code that type-checks against `ViewableData` or relies on its API may break.
  - `forTemplate()` now declares a `: string` return type. Subclasses that override it without that return type will cause a fatal error.
- `ExpandableArrayList` constructor: `$data`, `$startExpanded` and `$emptyLabel` are now promoted `private` properties. The parameter list is unchanged, but subclasses can no longer rely on redeclaring or assigning these properties.
  - `$depth` is now `readonly`.
- `ExpandableArrayListField`: the `$list` property is now `private readonly`. It cannot be reassigned after construction (unconfirmed for subclasses; it was already private).
- `ExpandableArrayListField`: the field title is now HTML-escaped when it is rendered (`htmlspecialchars`).
  - A title that contained intentional HTML markup will now show as literal text.
  - Fix: remove the markup from the title.
- Constructor `$title` parameters of `ExpandableArrayListField` and `ExpandableJsonField` are now explicitly nullable (`?string`). This is not breaking by itself.

### Composer

- `silverstripe/framework` raised from `^5.0` to `^6.0`.
- `silverstripe/admin` raised from `^2.0` to `^3.0`.
- Fix: upgrade the site or module to Silverstripe 6 first. Silverstripe 5 projects cannot use this branch.
- The empty `require-dev` section was removed from composer.json.
