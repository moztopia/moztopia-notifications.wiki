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

The current documented runtime source tag is `0.9.2` “Whisper.” Install it for a reproducible integration:

```sh
composer require moztopia/notifications:0.9.2
```

Composer can also select the current tagged version normally:

```sh
composer require moztopia/notifications
```

Numeric tag `0.9.2` is immutable and [promotion PR #18](https://github.com/moztopia/moztopia-notifications/pull/18) is merged into `main`. A numeric source tag is distinct from a named GitHub Release. Neither establishes real-device verification or production readiness. Use `dev-develop` only for deliberate evaluation of moving changes.

Confirm the installed version:

```sh
composer show moztopia/notifications
```

If Composer reports the requested version unavailable, confirm that Packagist has indexed its Git tag and refresh the local Composer metadata cache if needed. Do not lower global stability settings to hide a missing release. For PHP/Laravel constraint conflicts, compare the host runtime and dependencies with package requirements rather than bypassing platform checks.

## Upgrade from 0.9.0 or 0.9.1

```sh
composer require 'moztopia/notifications:^0.9.2'
```

Replace temporary development-branch/hash constraints with this numeric constraint. A custom VCS repository is not needed for published versions; remove an entry added solely for the temporary branch when appropriate. If upgrading directly from 0.0.2, these same additive migration steps are required; the old schema-free 0.0.2 → 0.9.0 upgrade does not cover 0.9.2.

Preserve the already applied initial migration and existing records. Copy only `vendor/moztopia/notifications/database/migrations/2026_11_12_000001_add_push_categories_to_moztopia_notification_preferences.php` into the host's migrations directory, inspect it, and run `php artisan migrate`. Do not republish the initial migration under a new timestamp, edit its migration record or reset the database. The new nullable JSON column preserves legacy preferences and history. Merge the new empty `push_categories` and `android_channels` config maps into published configuration as needed, rebuild config cache and restart workers through the host's normal rollout process.

Rolling back the additive migration drops only `push_categories`, losing its overrides. Coordinate compatible old code and worker shutdown/restart before removing the column; new code must not write it after rollback. Application policy/channel config is separate from the schema rollback.

The 0.9.1 initial-migration fix names the history morph index `mn_history_notifiable_index`, fitting the MySQL/MariaDB 64-character limit. Existing installations need no index rename. See the [0.9.2 changelog](https://github.com/moztopia/moztopia-notifications/blob/0.9.2/CHANGELOG.md).

## Service provider and configuration

Laravel discovers `Moztopia\Notifications\NotificationsServiceProvider` automatically. If discovery is disabled, register that class in the consuming application's `bootstrap/providers.php`.

```sh
php artisan vendor:publish --tag=moztopia-notifications-config
php artisan vendor:publish --tag=moztopia-notifications-migrations
php artisan migrate
```

For a fresh installation, publish and apply both migrations. The initial migration creates five tables; the additive migration then adds the push-only category preferences:

- `moztopia_notification_history`
- `moztopia_notification_preferences`
- `moztopia_notification_devices`
- `moztopia_notification_messages`
- `moztopia_notification_deliveries`

It leaves an existing application `notifications` table untouched. The package history model extends Laravel's `DatabaseNotification`; use `NotificationHistoryService` for package history rather than `$user->notifications`, which belongs to the host application's usual notification table.

The initial migration's rollback drops all five package tables and their data. Do not roll back a production installation as an uninstall shortcut. Future schema changes after a published version must use forward migrations.

Configure [credentials](Configuration), start the [worker and recovery schedule](Operations), then register devices through your own authenticated routes.
