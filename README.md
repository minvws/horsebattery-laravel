# HorseBattery Password Generator Laravel Package (minvws/horsebattery-laravel)

A Laravel package providing a Service Provider and facade for the
[HorseBattery](https://github.com/minvws/horsebattery) password generator
package.

## Installation

### Requirements

- PHP >= 8.1
- Composer
- Laravel 10, 11, 12 or 13
- [minvws/horsebattery](https://github.com/minvws/horsebattery) ^1.1.3
  (installed automatically as a dependency)

### Install

Install the package via Composer:

```sh
composer require minvws/horsebattery-laravel
```

## Usage

Use the facade:

```php
use MinVWS\HorseBattery\Laravel\Facades\PasswordGenerator;

PasswordGenerator::generate(4, '-');

// result: Aandeel-Bijkomende-Deregulering-Handelingen
```

See the [HorseBattery documentation](https://github.com/minvws/horsebattery) for
more information.

## Development

Run the tests, static analysis (PHPStan and Psalm) and code style checks with:

```sh
composer test
```

## Contributing

If you encounter any issues or have suggestions for improvements, please open an
issue or submit a pull request on the
[GitHub repository](https://github.com/minvws/horsebattery-laravel). For
non-trivial changes, we recommend opening an issue first so we can discuss your
planned changes. This increases the chance that your pull request will be
accepted.

## License

This repository is released under the EUPL-1.2 license. See [LICENSE](./LICENSE)
for details.

This repository follows the
[REUSE Specification](https://reuse.software/spec-3.3/). See
[REUSE.toml](./REUSE.toml) for details.

## Part of iCore

This package is part of the iCore project.
