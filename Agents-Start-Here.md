# Agents Start Here

This page is for an AI agent integrating `moztopia/notifications` into a Laravel application. Read the consuming repository's own instructions first. This is a reusable Composer package, not a Laravel application scaffold.

## Read before changing an application

1. Read [Installation](Installation), [Configuration](Configuration) and [Public API](API).
2. Read [Architecture](Architecture), especially idempotency and the concurrency boundary, before changing dispatch or device handling.
3. Read [Operations](Operations) and [Security](Security) before configuring queues, credentials, logging or retention.
4. For a Flutter consumer, read [Flutter](Flutter) and agree who owns Android FCM and direct iOS APNs client integration.
5. Read [Testing](Testing). Provider acceptance, device receipt, OS display and user interaction are separate observations.

Do not assume permission to deploy, reset an existing database, change authentication, rotate keys, publish the host application or modify unrelated repositories. Follow the host project's change controls and preserve existing data and contracts.

## Discover the host's actual setup

- Verify Laravel/PHP versions against the current Composer constraints; do not infer deployed versions from a local CLI alone.
- Confirm the authenticated recipient model uses UUID IDs and the default transactional database connection shared with package tables.
- Inspect existing queue connection, failed-job handling, scheduler, application validation/policies and safe API response conventions.
- Determine the application identifier, FCM project identity, APNs bundle/team/environment and client installation-ID policy from the host configuration. Do not copy identifiers or secrets from another project.
- Ask for missing credentials through the host's approved secret-management process. Never commit them, echo them in logs or paste provider responses containing tokens into issues.

## Install and migrate

Install the public package through Packagist; no custom repository or GitHub authentication is required. Use numeric source tag `0.9.2` “Whisper” for reproducible testing, or the documented numeric constraint. [Main promotion PR #18](https://github.com/moztopia/moztopia-notifications/pull/18) is merged. Read the [0.9.2 changelog](https://github.com/moztopia/moztopia-notifications/blob/0.9.2/CHANGELOG.md) and [Installation](Installation) before upgrading. Use `dev-develop` only for deliberate moving-target evaluation; record exactly what was tested. No device-delivery claim follows from a tag or mocked tests.

Fresh installations publish and run both migrations. Existing installations apply only the additive preference migration, retaining the original migration record and all data. Never republish the initial schema under a new timestamp or reset the host database. All five package tables use `moztopia_notification_`; the package must not take over an existing `notifications` table.

Laravel discovers `NotificationsServiceProvider`. Do not copy package source into the application or add application scaffold/base classes to the package.

## Use these application-facing classes

- `Moztopia\Notifications\NotificationPayload` for provider-neutral payloads.
- `Moztopia\Notifications\Services\NotificationService` for `send()` and `sendMany()`.
- `Moztopia\Notifications\Services\NotificationDeviceService` for registration, rotation, push settings, owner-scoped removal and explicitly authorized reassignment.
- `Moztopia\Notifications\Services\NotificationPreferenceService` for global/push/category and independent push-only category preferences.
- `Moztopia\Notifications\Services\NotificationHistoryService` for pagination, unread count, read/unread changes and cancellation-aware deletion.

Use the [copyable API examples](API). Do not call the internal `NotificationPushMessage` through `$user->notify()`, invoke channels with multiple tokens, create new recipient history inside device retries, or write lifecycle models directly. `$user->notifications` remains the host's ordinary notification relation; it is not this package's history API.

The host owns authenticated routes, request validation, policies and resource serialization. Pass the authenticated/authorized recipient model to services. Never treat a device UUID, installation ID or push token as authentication, and never let a client choose arbitrary owner IDs or server transport scope. Scope all history/device mutations to that recipient.

## Preserve the lifecycle contract

One logical event creates at most one history row per recipient and one delivery intent per eligible device. Reuse an application event key for retries/repeated submission; changing payload or target under the same key does not replace the original event. No key deliberately creates a new event.

Global/category disablement suppresses new history and push. Global push-only, per-category push-only and device-only disablement preserve history. Server history-only policy is a ceiling; recipients cannot override it. Configure Android channel IDs on the server and create matching channels on the client. Recheck current eligibility in workers. Removal, reassignment, rotation and cancellation must keep using the package services so their coordination boundary is preserved.

Deleting visible history must cancel pending deliveries and retain deduplication metadata. Do not replace that operation with raw SQL or native model deletion. Never resurrect accepted/skipped/permanently failed intents as part of an unrelated retry.

All package-owned entities use UUIDv7. Generation is a counter used to invalidate stale work, not an entity identifier. Never serialize a token or notification payload into queue jobs. Keep the package independent of application business categories.

## Configure operations and clients

Use an existing durable Laravel queue connection, run workers for the configured notification queue, and schedule recovery and cleanup. Respect timeout/retry-after ordering. Recovery is required even with healthy workers because enqueue can fail after database commit. Keep application-specific routing and middleware out of the package.

Only FCM transport dependencies are permitted from Firebase. Do not introduce Firebase authentication, databases, analytics or hosted notification management. iOS uses APNs directly. Do not replace the existing channel packages with custom HTTP clients.

The Flutter client obtains transport tokens, reconciles rotation on startup, unregisters while the old session is still authenticated, manages permission changes and handles taps/deep links. `flutter_local_notifications` is local presentation, not a remote APNs token client. Avoid double display when the OS already displayed a remote alert.

## Verify and hand off honestly

Run the package's Pest suite and formatting checks when modifying the package. In the consumer, test route authorization, UUID model compatibility, the actual database engine, queue connection, scheduler, after-commit behavior, token changes, preference changes and history deletion. Do not rely solely on `Notification::fake()`; it cannot establish independent provider retries or real transport delivery.

The package has provider-mocked automated checks and a two-connection SQLite coordination test. That is not proof of the consumer's database/queue deployment or real-device delivery. Run the documented Android/iOS smoke procedure and record provider acceptance, observed receipt, display and tap separately. Do not fabricate receipt states or implement deferred acknowledgment endpoints/storage during routine integration.

Handoff evidence should state the selected package version, host Laravel/PHP versions, migration/configuration status, queue/scheduler status, tests actually run, real-device observations and remaining gaps. Do not report the integration production-ready while credentials, client work or smoke evidence remain missing.

## If maintaining this package

Keep names consistently `Notification`-prefixed and table names `moztopia_notification_`-prefixed. Preserve independent device retries and the tested locking boundary. Add focused Pest regression coverage for changed behavior. Use forward migrations after a version has been applied to data that must be preserved. Update the wiki locally through its Git clone and track wiki work under the parent repository's issues/Project; GitHub wikis have no PR surface.

Keep public code/examples free of credentials, internal domains, workstation paths and proprietary details about other applications. Report any compatibility limitation or unverified behavior explicitly.

Before pushing package changes or merging a main promotion, follow the parent repository's root `AGENTS.md` wiki gate: update impacted wiki pages, verify examples/links and version wording, publish via the local wiki Git clone, and record the exact published commit on the issue/PR. For changes with no wiki impact, record the reviewed pages and reason explicitly. Documentation publication is a prerequisite, not a post-release follow-up.
