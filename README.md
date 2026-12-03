# Laravel Exception Notifications

An easy way to send emails with stack trace whenever an exception occurs on the server for Laravel applications.

![sneaker example image](sneaker.png?raw=true "Sneaker")

## About this fork

This is a maintained fork of [squareboat/sneaker](https://github.com/squareboat/sneaker), based on the fork by [bryanrscott](https://github.com/bryanrscott/sneaker). It is published on Packagist as `gizmocraftcom/sneaker`.

Changes compared to the original package:

- Supports PHP 8.5 and 8.6, and Laravel 12 and 13
- Supports `symfony/error-handler` 8
- Requires stable dependencies (`minimum-stability: stable`)

The PHP namespace is still `SquareBoat\Sneaker`, so switching from `squareboat/sneaker` only requires changing the package name in `composer.json`.

## Requirements

| Version | PHP | Laravel |
|---|---|---|
| 6.x | 8.5, 8.6 | 12, 13 |

The Composer constraints also allow Laravel 8 to 11, but those versions are not tested with PHP 8.5.

## Install

### Install via Composer

```bash
composer require gizmocraftcom/sneaker
```

If you are switching from `squareboat/sneaker`, remove it first:

```bash
composer remove squareboat/sneaker
composer require gizmocraftcom/sneaker
```

The service provider is registered automatically through Laravel package discovery.

### Add Sneaker's exception capturing

#### Laravel 11 and later

Add exception capturing to `bootstrap/app.php`:

```php
use Illuminate\Foundation\Configuration\Exceptions;

return Application::configure(basePath: dirname(__DIR__))
    // ...
    ->withExceptions(function (Exceptions $exceptions) {
        $exceptions->report(function (\Throwable $e) {
            app('sneaker')->captureException($e);
        });
    })->create();
```

Laravel only calls report callbacks for exceptions that should be reported, so exceptions listed in `dontReport` are not sent.

#### Laravel 10 and earlier

Add exception capturing to `app/Exceptions/Handler.php`:

```php
public function report(\Throwable $exception)
{
    if ($this->shouldReport($exception)) {
        app('sneaker')->captureException($exception);
    }

    parent::report($exception);
}
```

## Configuration

Publish the configuration file and the email views with this command:

```bash
php artisan vendor:publish --provider="SquareBoat\Sneaker\SneakerServiceProvider"
```

The config file is published to `config/sneaker.php`. It has the following options.

### silent

Sneaker is silent by default (`'silent' => true`), because you probably don't want error emails from your development environment.

```php
'silent' => env('SNEAKER_SILENT', true),
```

To send emails when an exception occurs, set `SNEAKER_SILENT=false` in your `.env` file.

### capture

The list of exception types that are captured. Add the exception classes you want error emails for. By default, only fatal errors are captured:

```php
use Symfony\Component\ErrorHandler\Error\FatalError;

'capture' => [
    FatalError::class,
],
```

Use `'*'` to capture every exception:

```php
'capture' => [
    '*',
],
```

### to

The recipients of error emails. Set `SNEAKER_TO` in your `.env` file. Separate multiple addresses with commas.

```php
'to' => explode(',', env('SNEAKER_TO', '')),
```

### ignored_bots

Exceptions caused by requests from these bots don't send error emails.

```php
'ignored_bots' => [
    'googlebot',        // Googlebot
    'bingbot',          // Microsoft Bingbot
    'slurp',            // Yahoo! Slurp
    'ia_archiver',      // Alexa
],
```

## Customize

The `vendor:publish` command above also copies the email subject and body views to `resources/views/vendor/sneaker`. Edit them there.

> Don't run the command again after you have customized the views, or your changes may be overwritten.

The thrown exception is passed to the views as `$exception`.

## Test your integration

To check that Sneaker is configured correctly, run the `sneaker:sneak` Artisan command:

```bash
php artisan sneaker:sneak
```

It throws a `SquareBoat\Sneaker\Exceptions\DummyException`, which Sneaker captures and sends to your configured recipients.

## Security

If you discover a security issue, please report it privately through [GitHub security advisories](https://github.com/gizmocraftcom/sneaker/security/advisories/new) instead of the public issue tracker.

## Credits

- [Amit Gupta](https://github.com/akaamitgupta) and [SquareBoat](https://squareboat.com), the original authors
- [Bryan Scott](https://github.com/bryanrscott), for the Laravel 11 fork
- [All Contributors](../../contributors)

## License

The MIT License. Please see [License File](LICENSE.md) for more information. Copyright © 2016 [SquareBoat](https://squareboat.com).
