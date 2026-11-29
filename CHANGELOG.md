# Changelog

## [Unreleased] — from start to 1ce2706 (2026-11-29)

### Added
- Initial release of the module: render a PHP array (associative, indexed or nested) as an expandable HTML list, for use in the CMS or in templates.
- Associative arrays display as key/value lists and indexed arrays as bullet lists. Nested arrays can be opened and closed individually. The first two levels start open and deeper levels start collapsed.
- Long lists show the first 25 rows and a "Show N more / Show less" button. Each nested list has its own button.
- Values are tagged by type (numbers, booleans, dates, null, objects, HTML, strings). Silverstripe database field types are recognised too. Each type has its own CSS class for styling.
- Long strings are truncated at 200 characters and expand on click. Truncation can be turned off.
- Strings that contain HTML are shown as escaped source code by default. A new `setAllowHtmlAsIs()` option renders them as real HTML instead.
- Nested lists can show a custom summary label taken from chosen keys, for example a name, instead of "{…} 5 keys".
- A CMS form field, `ExpandableArrayListField`, shows an array inside any form or `getCMSFields()`, with an optional heading and chainable setters.
- A JSON form field, `ExpandableJsonField`, takes a JSON string and displays it the same way.
- Optional starter stylesheet (`ExpandableArrayList.css`), loaded automatically in the CMS. It shows chevron toggles and a tree guide line, and styles the open and closed states.
- The template can be overridden in a theme.
- Developer documentation, a README, contributing guide, licence, and project tooling: GitHub Actions CI and maintenance workflows, issue and PR templates, PHPCS, PHPStan, PHPUnit config, `.editorconfig` and `.gitattributes`.

### Dependencies
- Requires `silverstripe/framework` ^5.0 and `silverstripe/admin` ^2.0. No composer package delta was supplied, so nothing is listed as added, updated or removed.

### ⚠️ Review carefully
- `allowHtmlAsIs` renders raw HTML without escaping. Only enable it for trusted data, as untrusted content could lead to XSS.
- The list uses inline `onclick` handlers, which a strict Content-Security-Policy would block.
- The form field's `$title` is output unescaped inside an `<h2>`. Do not pass user-supplied text as the title.
- `composer.json` sets `minimum-stability` to `dev`. The latest commit changed `composer.json`, but its diff was not included, so check that file.
- The module targets Silverstripe 5 (framework ^5.0, admin ^2.0), so it is not compatible with Silverstripe 6 as it stands.
