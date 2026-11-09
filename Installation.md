# Installation

## Requirements

- Laravel 12 or 13 with PHP 8.4.27+ or 8.5.12+.
- Persisted UUID recipient models. Laravel's standard `Notifiable` trait remains compatible.
- A transactional default database connection shared by package records and recipient models. Do not split these models across databases or connections.
- A durable Laravel queue and a running worker; a scheduler for recovery and cleanup.
- PHP extensions required by Laravel, Kreait and Pushok, including cURL, OpenSSL, JSON and the selected database driver. Pest development additionally needs its usual XML/DOM/mbstring extensions.

This package deliberately has no Laravel application scaffold, `artisan` application, controllers or routes.

## Composer

The package is registered on [Packagist](https://packagist.org/packages/moztopia/notifications), and its GitHub repository is public. No custom VCS repository or GitHub credential is required for the public package.

The current tagged integration checkpoint is `0.0.2`. Install it for a reproducible integration:

```sh
composer require moztopia/notifications:0.0.2
```

Composer can also select the current tagged version normally:

```sh
composer require moztopia/notifications
```

The planned `0.9.0` “Whisper” main-branch release remains pending. The `0.0.2` integration checkpoint does not establish real-device verification or production readiness. Use `dev-develop` only when deliberately evaluating moving development changes.

Once the planned tag is published, pin the initial integration explicitly:

```sh
composer require moztopia/notifications:0.9.0
composer show moztopia/notifications
```

If Composer reports the requested version unavailable, confirm that its Git tag has been published and indexed. Do not lower global stability settings to hide a missing release. For PHP/Laravel constraint conflicts, compare the host runtime and dependencies with package requirements rather than bypassing platform checks.

## Service provider and configuration

Laravel discovers `Moztopia\Notifications\NotificationsServiceProvider` automatically. If discovery is disabled, register that class in the consuming application's `bootstrap/providers.php`.

```sh
php artisan vendor:publish --tag=moztopia-notifications-config
php artisan vendor:publish --tag=moztopia-notifications-migrations
php artisan migrate
```

The single publishable migration creates five tables:

- `moztopia_notification_history`
- `moztopia_notification_preferences`
- `moztopia_notification_devices`
- `moztopia_notification_messages`
- `moztopia_notification_deliveries`

It leaves an existing application `notifications` table untouched. The package history model extends Laravel's `DatabaseNotification`; use `NotificationHistoryService` for package history rather than `$user->notifications`, which belongs to the host application's usual notification table.

The migration's rollback drops all five package tables and their data. Do not roll back a production installation as an uninstall shortcut. Future schema changes after a published version must use forward migrations.

Configure [credentials](Configuration), start the [worker and recovery schedule](Operations), then register devices through your own authenticated routes.
