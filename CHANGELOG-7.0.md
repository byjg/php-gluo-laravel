# Changelog - Version 7.0

## First release

7.0.0 is the first release of `byjg/gluo-laravel`; it follows the version of the ByJG components it
connects. It ships:

- `GluoServiceProvider`, auto-discovered, which switches each connector on only when its component
  is installed, and the `php artisan gluo:install` command.
- The **OpenAPI connector** (`byjg/swagger-test`): contract tests through the Laravel kernel
  (`LaravelRequester`) and a middleware that validates requests and responses against the
  specification at runtime.
- The **state machine connector** (`byjg/statemachine`): machines defined in configuration and built
  through the container, models with a state (`HasStateMachine`, `StatefulModel`) and the
  `CanTransitionTo` validation rule (an illegal move is a `422`).

There is no earlier version, so there are no breaking changes.

## Requirements

- PHP 8.3, 8.4, 8.5 and 8.6: `"php": ">=8.3 <8.7"`. PHP 8.6 needs Laravel 13 (see Continuous
  Integration below).

### ByJG dependencies

- `byjg/statemachine` `^7.0` and `byjg/swagger-test` `^7.0`, both optional (each enables its connector).

## Toolchain

- PHPUnit updated to `^12.5`.
- Psalm is installed as `psalm/phar` instead of `vimeo/psalm`.

  `vimeo/psalm` lists the PHP versions it supports and no published release includes
  8.6, so as a dev dependency it made `composer install` fail on the 8.6 build job
  before any test ran. `psalm/phar` requires only `php ^8.2` and bundles its own
  dependencies, so it installs on every PHP version in the matrix and cannot conflict
  with the project's. Psalm itself still refuses to *run* on 8.6, which is why the
  Psalm job uses 8.5. `composer psalm` runs it.

- PHPUnit 13 is deliberately **not** used. It requires PHP `>=8.4.1`, breaking the
  8.3 floor.

## Continuous Integration

- The build matrix covers PHP 8.3, 8.4, 8.5 and 8.6, each against Laravel 12 and 13,
  except PHP 8.6 with Laravel 12: Laravel 12 calls the deprecated `spl_object_hash()` and its
  `ArraySessionHandler` lacks `create_sid()`, which PHP 8.6 raises as a warning. Laravel 13 fixes both.
- The Psalm job runs on PHP 8.5.

## Housekeeping

- `phpunit.xml.dist` renamed to `phpunit.xml`.
