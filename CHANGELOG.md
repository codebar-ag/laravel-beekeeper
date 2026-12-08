# Changelog

All notable changes to `laravel-beekeeper` will be documented in this file.

## Unreleased

- PHP 8.6 and later are supported (`require.php` `^8.5`).

## v14.0.0 - 2026-12-08

### Breaking

- PHP 8.5 and Laravel 13 are required; older versions are no longer supported. PHP 8.4 support is
  dropped (`"php": "8.5.*"`); applications on PHP 8.4 stay on v13.x.

### Dependencies

- `require.php` narrowed from `8.4.*|8.5.*` to `8.5.*`; `illuminate/contracts` stays `^13.0`.
  No other dependency changed this month (`composer update` on PHP 8.5 resolves the same versions).
- CI tests PHP 8.5 only.
