# Installation

## Requirements

- Laravel 12 or 13 with PHP 8.4.27+ or 8.5.12+.
- Persisted UUID recipient models. Laravel's standard `Notifiable` trait remains compatible.
- A transactional default database connection shared by package records and recipient models. Do not split these models across databases or connections.
- A durable Laravel queue and a running worker; a scheduler for recovery and cleanup.
- PHP extensions required by Laravel, Kreait and Pushok, including cURL, OpenSSL, JSON and the selected database driver. Pest development additionally needs its usual XML/DOM/mbstring extensions.

This package deliberately has no Laravel application scaffold, `artisan` application, controllers or routes.

## Composer

After stable publication:

```sh
composer require moztopia/notifications
```

This repository has not yet established a stable Packagist release. To test the reviewed development source before publication, add a Composer VCS repository in the consuming application's `composer.json`:

```json
{
    "repositories": [
        {"type": "vcs", "url": "https://github.com/moztopia/moztopia-notifications"}
    ]
}
```

Then require the development line once the package has been integrated there:

```sh
composer require moztopia/notifications:dev-develop
```

A private repository requires normal Composer/GitHub authentication supplied outside source control. A local path repository can be used for development without a published release.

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
