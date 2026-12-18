# Font Awesome 6 Regular for PHP

The [Font Awesome 6 Regular](https://icon-sets.iconify.design/fa6-regular/) icon set from [Iconify](https://iconify.design), as a PHP enum with every icon name, plus the set's Iconify JSON data.

> [!IMPORTANT]
> This package is generated automatically by [abetwothree/iconify-sets](https://github.com/abetwothree/iconify-sets) from the [`iconify/json`](https://github.com/iconify/icon-sets) package. Do not edit it by hand. Open issues and pull requests in [abetwothree/iconify-sets](https://github.com/abetwothree/iconify-sets).

Browse the icons at [icon-sets.iconify.design/fa6-regular](https://icon-sets.iconify.design/fa6-regular/).

## Installation

```bash
composer require iconify-set/fa6-regular
```

## Usage

This package ties in seamlessly with the [Laravel Iconify API](https://github.com/abetwothree/laravel-iconify-api) for rendering icons in a Laravel application. However, this package also works standalone for your personal use as needed.

Each icon is a case of the string-backed `IconifySet\Fa6Regular` enum. The case value is the full Iconify icon name.

```php
use IconifySet\Fa6Regular;

$icon = Fa6Regular::Message;

// 'fa6-regular:message', the full Iconify icon name
$icon->value;

// Fa6Regular::Message
Fa6Regular::from('fa6-regular:message');

// null
Fa6Regular::tryFrom('fa6-regular:not-an-icon');
```

Case names are the icon names in StudlyCase: `account-check` becomes `AccountCheck`. A part of a name that starts with a digit gets a `_` in front, so `1-2-3` becomes `_1_2_3`. The names `class` and `namespace` also get a `_` in front: `_Class` and `_Namespace`. Icon aliases have their own cases, so the enum can have more cases than the icon count below.

Cases for icons that Iconify has hidden are marked `@deprecated`. They still render, but Iconify no longer lists them.

## Using it with Laravel Iconify API

This package works on its own. The enum and the JSON data need no other package.

To render these icons in a Laravel app, install it alongside [Laravel Iconify API](https://github.com/abetwothree/laravel-iconify-api). That package serves Iconify icons from your Laravel app to Iconify's on-demand icon components, and renders icons inline as SVG in Blade views and PHP. It reads the icon data from this package, so your app does not need Iconify's npm icon sets. See its README for setup.

## Icon set details

| | |
|---|---|
| Iconify prefix | `fa6-regular` |
| Icons | 163 |
| Deprecated icons | 1 (hidden by Iconify, still rendered) |
| Author | [Dave Gandy](https://github.com/FortAwesome/Font-Awesome) |
| License | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (`CC-BY-4.0`) |
| Category | Archive / Unmaintained |
| Upstream version | 6.7.2 |
| Grid height | 32px |
| Colors | Monotone (uses `currentColor`) |
| Tags | Precise Shapes |

## Included files

| Path | Contents |
|---|---|
| `src/Fa6Regular.php` | The `IconifySet\Fa6Regular` enum |
| `icons.json` | The full Iconify JSON for the set: icons, aliases and SVG bodies |
| `info.json` | The set's prefix and info, as in the npm package |
| `metadata.json` | Categories, themes, prefixes and suffixes |

## License

The icons are made by [Dave Gandy](https://github.com/FortAwesome/Font-Awesome) and licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (`CC-BY-4.0`). The same license applies to this package.
