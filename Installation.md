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

There is not yet a stable version tag. To evaluate the indexed development branch now:

```sh
composer require moztopia/notifications:dev-develop
```

After a stable version is tagged, normal stable installation becomes available:

```sh
composer require moztopia/notifications
```

The planned `0.9.0` “Whisper” release is not available until its numeric tag is published. Prefer that fixed version for a reproducible integration once released.

### Optional direct VCS installation

Use this alternative for a private fork or when deliberately bypassing Packagist. Add a Composer VCS repository in the consuming application's `composer.json`:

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

## Private GitHub installation

**The official package repository is now public, so these credentials are not needed for its normal Packagist installation.** This section is retained for private forks or private-source workflows; substitute the actual private repository URL where appropriate.

Packagist registration is not required for this method. Each developer or CI identity needs access to the private package repository. Being signed into GitHub in a browser does not authenticate Composer automatically.

### 1. Grant repository access and configure authentication

Use a short-lived GitHub fine-grained personal access token restricted to this repository, with repository metadata and **Contents: read-only** access. Complete any organization approval or SSO requirements. The account/token must actually be able to read `moztopia/moztopia-notifications`.

Open Composer's global authentication editor:

```sh
composer config --global --editor --auth
```

Merge this structure into the authentication file, replacing the placeholder privately and preserving existing entries:

```json
{
    "github-oauth": {
        "github.com": "<your-private-github-token>"
    }
}
```

This file is outside the application repository. Never put the token in `composer.json`, a repository URL, an issue or a committed file. If you choose project-local `auth.json` instead, add `/auth.json` to that application's `.gitignore` first. The placeholder above is not a usable credential.

For CI, supply the same JSON through the secret manager's `COMPOSER_AUTH` environment variable. Do not paste a real token into a shell command that may enter history or job logs.

See [Composer's private authentication instructions](https://getcomposer.org/doc/articles/authentication-for-private-packages.md).

### 2. Add the package source to the consuming application

Merge the VCS entry shown above into the **application's root** `composer.json`; preserve existing repositories, requirements and scripts. Repository declarations inside dependencies do not supply the application's package sources.

Equivalent Composer command:

```sh
composer config repositories.moztopia-notifications vcs https://github.com/moztopia/moztopia-notifications
```

The repository URL contains no credential and can be committed normally. Review the resulting `composer.json` diff under the host project's controls.

### 3. Install a version

**Planned release: `0.9.0` “Whisper.” It is not available until that numeric tag has been published.** Once available, select the exact version for a reproducible initial integration:

```sh
composer require moztopia/notifications:0.9.0
composer show moztopia/notifications
```

Use the `dev-develop` command above only when deliberately evaluating the current development branch before release. A GitHub release title alone does not provide a Composer version: the repository needs the corresponding Git tag and its root `composer.json`.

Proceed with configuration publication and migration below. Review/commit application dependency changes according to the consuming repository's own policy.

### Troubleshooting

- **Repository not found / HTTP 404:** verify the account has access, the token selects this repository, and any organization approval/SSO requirements are satisfied.
- **HTTP 401/403:** check token expiry, read permissions and the active Composer authentication location. Do not share token-bearing diagnostics.
- **Requested version unavailable:** verify that `0.9.0` actually exists as a Git tag; it is currently a planned release. Do not lower global stability settings to hide a missing tag.
- **PHP/Laravel constraint conflict:** compare the host's effective runtime and dependencies with package requirements; do not bypass platform checks.

No Private Packagist subscription or GitHub Packages registry is needed. Composer reads the package metadata and tags from GitHub. A local path repository remains available for development without a published release. See [Composer VCS repositories](https://getcomposer.org/doc/05-repositories.md#vcs).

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
