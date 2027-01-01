# Changelog

All notable changes to the Phalcon Kit App skeleton are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and releases follow [Semantic Versioning](https://semver.org/).

## [4.3.1] - 2027-01-01

### Changed

- Lock Core 4.3.2, which adds PHP 8.6 support, and update PHP_CodeSniffer to
  4.0.5.

## [4.3.0] - 2026-12-31

### Changed

- Require Phalcon and matching IDE stubs `^5.25.0`; pin CI to the
  checksum-verified Phalcon 5.25.0 archive and refresh the application lockfile.
  See the Phalcon 5.25 migration guide.
- Require Core `^4.3` and lock Core 4.3.0, and move the `dev-master` branch alias
  to `4.3.x-dev`.
- Move the migration runner to `phalcon/migrations` 5, remove its PHP 8.5 patch,
  and return an array from `devtools.php`, which version 5 requires. Version 5
  ignores `database.options`; see Core's Migration Runner Versions guide.
- Update PHPStan to 2.4, PHPUnit to 13.5, the Swoole IDE helper to 6.3, and the
  pinned `setup-php` action to 2.41.0.

### Security

- Update `vlucas/phpdotenv` to 5.8.1.
- Update PHPMailer to 7.5.3, `nette/php-generator` to 4.2.7, and `nette/utils` to
  4.1.7. `composer audit` reports no advisories.

## [4.2.0] - 2026-11-04

### Changed

- Require Core `^4.2` and lock Core 4.2.0. A request the permissions deny
  returns 403 when a user is signed in and 401 only when no user is signed in;
  before, every denial returned 401. Update clients that sign the user out on
  any 401. See the Core 4.2 migration guide.
- Regenerate models with `--no-model-interfaces`, so
  `scripts/regenerate-models.sh` and `.ps1` keep edits to
  `src/Models/Interfaces/*Interface.php` while refreshing the abstracts,
  abstract interfaces, and enums.
- Move the `dev-master` branch alias to `4.2.x-dev`.

## [4.1.3] - 2026-11-04

### Changed

- Lock Core 4.1.3: the debug and OAuth client providers have their own
  override variables (`PROVIDER_DEBUG`, `PROVIDER_OAUTH_2_CLIENT`), and
  `./bin/phalcon-kit --help` lists the real output formats and tasks.
- Link the environment variable, services, and request lifecycle guides from
  the README.

## [4.1.2] - 2026-11-04

### Changed

- Require Core `^4.1.1` and lock Core 4.1.2: `cli help <task>` forwards to any
  application task, and expected CLI errors print one `Error: <code>` line
  without a stack trace. The application `HelpTask` relies on Core 4.1.1 not
  parsing `cli help` against the help usage.

### Added

- Add an application `HelpTask` and grant it to the `cli` role, so
  `./bin/phalcon-kit cli help` lists the skeleton's commands and
  `cli help <task>` prints that task's usage with status 0. Before, both were
  forwarded to the not-found error with status 1.

## [4.1.1] - 2026-11-04

### Changed

- Require and lock Core 4.1.1: `cli <task> help` and a bare `cli <task>` print
  the task usage and exit 0, and a denied or unknown task reports
  `Error: <code>` on stderr instead of the generic usage. (`cli help <task>`
  needed the application `HelpTask` added after this release.)
- Lock PHPStan 2.3.4 and the Swoole IDE helper 6.2.4 (development only).

### Fixed

- Grant the `cli` role the skeleton's `CronTask` (`run`, `help`), so
  `./bin/phalcon-kit cli cron run` runs scheduled work instead of being
  forwarded to the not-found error with status 1.

## [4.1.0] - 2026-11-03

### Changed

- Require and lock Core 4.1.0, which resets the cached identity, ACL roles,
  and audit parent link between requests in long-running workers, exits the
  CLI with status 1 when a command fails, and removes parsed task options from
  positional action arguments.
- Exit `bin/phalcon-kit` with Core's status code, so a failed command returns
  1 to shells, cron, and CI instead of 0. Move the `dev-master` branch alias to
  `4.1.x-dev`.

## [4.0.4] - 2026-11-03

### Security

- Require PHPUnit `^13.4.4` and lock 13.4.6, fixing code execution by other
  local users through a shared temporary directory (CVE-2026-119193). This is a
  development dependency.

### Changed

- Require and lock Core 4.0.4 for per-record audit snapshots without empty
  update rows, strict REST `limit`/`offset` validation (invalid values return
  HTTP 400), `--password-stdin` alongside global CLI options, and ACL role
  inheritance read from `permissions.roles.<role>.inherit`.

### Documentation

- Link the Core guide for enabling the opt-in audit trail per model.

## [4.0.3] - 2026-10-23

### Changed

- Require and lock Core 4.0.3 for injectable OpenAI transports and optional
  Responses billing usage capture, including cache-write counters.

### Documentation

- Link the Core guide for OpenAI transport injection and optional Responses usage capture.

## [4.0.2] - 2026-10-16

### Security

- Lock Flysystem 3.36.0, including its fix for malformed UTF-8 paths that
  could bypass control-character validation (CVE-2026-102601).

### Changed

- Require and lock Core 4.0.2 for Phalcon 5.23 compatibility fixes,
  relationship setter and cache consistency, and refreshed runtime dependencies.
- Require Phalcon and matching IDE stubs `^5.23.0`; pin CI to the
  checksum-verified Phalcon 5.23.0 archive and refresh the application lockfile.
- Refresh compatible runtime dependencies and require PHPStan `^2.3.1` and
  PHPUnit `^13.4.3`; update PHPUnit configuration for dependency resolution
  without deprecated execution-order settings.
- Update the pinned PHP setup action to 2.40.0.

## [4.0.1] - 2026-09-29

### Added

- Application CLI bridges and scoped grants for Core's existing scaffold and
  user tasks, with dispatch tests that do not require a database.

### Changed

- Require and lock Core 4.0.1 so account commands include safe password input,
  native password hashing, and the standard user-role relation.
- Rebuild the README around installation, database setup, resource generation,
  authentication, application commands, and practical guides. Consolidate upgrade
  instructions into the shared migration directory with consistent steps.

## [4.0.0] - 2026-09-24

### Changed

- Refresh the Core lock with mapped OAuth model support, preserved validation
  errors, and documented retained-feature contracts.
- Align the Core lock with the 29-table fresh baseline and reusable SQL-file
  migration helpers. Document opt-in adoption and preservation of existing schemas.
- Remove the empty `1.0.0` migration placeholder so fresh installations do not
  record a spurious version before the optional Core baseline.
- Require a fresh baseline and application-owned SQL migration in CI.
- Fix standalone migration command syntax in Unix and PowerShell helpers, remove
  implicit `--force`, and generate connection-local foreign-key references.
- Apply reviewed Core IDE-stub and PHP 8.5 migration-runner patches through the
  development Composer install, with committed local patch copies and lockfile.

- Align App with Core at 4.0.0, intentionally skipping App 3.x. Require Core
  `^4.0` and lock its published stable 4.0.0 release. Keep the `4.0.x-dev` alias
  for deliberate development testing.
- Publish stable installation and upgrade instructions with the 4.x-only
  support policy and verified public Composer installation path.
- Require Phalcon and matching IDE stubs `^5.22.0`; use the checksum-verified
  Phalcon 5.22.0 archive in CI and refresh the application lockfile.
- Document Core 4.0 removals, application-owned schema and maintenance data,
  empty seed defaults, and application acceptance checks.
- Verify the bootstrapped skeleton's unconfigured database commands perform no
  database access and create no seed accounts.
- Maintain only App 4.x with Core 4.x. Earlier releases are end of life, with
  no bug fixes, security fixes, or backports.
- Refresh the locked PHPStan and PHPUnit development tools and their
  supporting packages.

## [2.0.7] - 2026-09-21

### Changed

- Raise the Phalcon runtime and IDE-stub requirements to `^5.21.0`, refresh
  the application lockfile, and pin CI to the checksum-verified 5.21.0 release
  built with Zephir 1.5.0.
- Document the inactive-transaction exception and native `findFirst()` eager
  loading changes. Require Core `^3.10.8` for native typed model-property
  compatibility and add an application model-loading regression.

## [2.0.6] - 2026-09-12

### Security

- Make `.env.example` explicitly deny cross-origin access and disable debug
  output. Add a required private JWT signing-key setting without shipping a
  shared secret, and document generation, persistence, rotation, and explicit
  credentialed CORS origin allowlists.
- Add a separate private encryption-key setting and document the new Core key
  format, existing-ciphertext migration, password-reset hooks, and OAuth state
  upgrade requirements.
- Require Core `^3.10.7` and lock Core 3.10.7 so new projects receive private-key
  enforcement, session renewal, identity/ACL invalidation, CORS/query hardening,
  expiring reset/OAuth flows, and nested-write ownership fixes. Document renewed
  session cookies and custom persistence responsibilities.
- Preserve independent App and Core versions, existing token/session lifetimes,
  and encryption migration requirements.

## [2.0.5] - 2026-09-11

### Fixed

- Require Phalcon Kit Core `^3.10.6` and update the committed lockfile to
  Core 3.10.6 so new projects inherit JWT validation enforcement and generic
  unauthorized responses before identity lookup or refresh-token issuance.

### Changed

- Document JWT upgrade behavior and the independent App and Core version
  numbers, including how the dependency constraint and lockfile select Core.

## [2.0.4] - 2026-08-28

### Changed

- Raised the application runtime, matching IDE-stub, and checksum-verified CI
  baselines to Phalcon 5.20.3 so new projects receive its ACL, authentication,
  storage, event-cancellation, routing, validation, and parser hardening.
- Require Phalcon Kit Core 3.10.5 for its Phalcon 5.20.3 runtime floor,
  compatibility coverage, cache deserialization policy, and final
  `rest:beforeSave` denial behavior.
- Updated the checkout and PHP setup actions to immutable, Node.js
  24-compatible releases for warning-free CI execution.

## [2.0.3] - 2026-08-26

### Changed

- Raised the application runtime and CI baseline to Phalcon 5.20.2 with Zephir
  1.3.0, using its native literal-route index fix. The latest official 5.20.1
  IDE stubs remain compatible because Phalcon 5.20.2 changes no public API.
- Require Phalcon Kit Core 3.10.4 for its Phalcon 5.20.2 runtime floor and
  removal of the superseded Router notice workaround.
- Aligned PHPUnit with Phalcon 5.20.2's stricter test posture by failing on
  notices, deprecations, and PHPUnit deprecations and printing each trigger.

## [2.0.2] - 2026-08-25

### Fixed

- Require Phalcon Kit Core 3.10.3 so the runtime version reports the correct
  Core release number.

## [2.0.1] - 2026-08-25

### Changed

- Raised the application, IDE-stub, and CI baseline to Phalcon 5.20.1 so new
  projects start on the framework's security-hardened release.
- Require Phalcon Kit Core 3.10.2 for its Phalcon 5.20.1 compatibility coverage
  and narrowly scoped Router notice workaround.

## [2.0.0] - 2026-08-20

App 2.0.0 establishes a modern project layout and intentionally changes the
supported entrypoint and application configuration contracts from App 1.x.

### Changed

- Require PHP 8.5, Phalcon 5.19, and Phalcon Kit Core 3.10.1.
- Move Composer-autoloaded application classes from `app/` to `src/` and
  simplify the root configuration class from `App\Config\Config` to
  `App\Config` at `src/Config.php`.
- Keep application runtime entrypoints in `bin/` and move migrations,
  scaffolding, and maintainer helpers to `scripts/`.
- Replace the legacy Phalcon DevTools wrappers with `phalcon/migrations` 3.
- Make web, CLI, test, and devtool entrypoints independent of the current
  working directory.
- Replace the legacy Apache boilerplate with a minimal public-root router and
  conservative security headers.
- Commit the Composer lockfile for reproducible project creation.
- Stop granting anonymous access to the Admin module example; applications can
  add role-specific Admin permissions deliberately.

### Added

- App-owned Composer QA scripts for validation, audit, PHPCS, PHPStan, and
  PHPUnit.
- A documented `.env.example`, modern repository documentation, GitHub CI,
  Dependabot configuration, and security policy.
- Cross-platform model generation and regeneration helpers.
- Safe scaffold defaults that preserve concrete models, skip application-owned
  controllers and tests, and use an app-owned abstract model extension point.
- An App 1.x to 2.0 upgrade guide for the breaking project-layout changes.
- An optional WebSocket module and `bin/websocket` entrypoint with a safe
  ping/pong protocol, loopback defaults, Swoole configuration, and tests.
- Development-only Swoole 6.2 IDE stubs so WebSocket code remains analyzable
  without requiring the extension for ordinary installs.

### Fixed

- Prevent bootstrap and Composer autoloader files from being included more than
  once in the same process.

### Removed

- Legacy root CLI, loader, web, and empty directory placeholder entrypoints.
- Unrestricted Apache CORS headers and unconditional HTTPS/domain redirects.
- Development stability and unused Composer plugin configuration.

## [1.0.0] - 2025-07-09

- Published the legacy application skeleton.

[4.3.1]: https://github.com/phalcon-kit/app/compare/4.3.0...4.3.1
[4.3.0]: https://github.com/phalcon-kit/app/compare/4.2.0...4.3.0
[4.2.0]: https://github.com/phalcon-kit/app/compare/4.1.3...4.2.0
[4.1.3]: https://github.com/phalcon-kit/app/compare/4.1.2...4.1.3
[4.1.2]: https://github.com/phalcon-kit/app/compare/4.1.1...4.1.2
[4.1.1]: https://github.com/phalcon-kit/app/compare/4.1.0...4.1.1
[4.1.0]: https://github.com/phalcon-kit/app/compare/4.0.4...4.1.0
[4.0.4]: https://github.com/phalcon-kit/app/compare/4.0.3...4.0.4
[4.0.3]: https://github.com/phalcon-kit/app/compare/4.0.2...4.0.3
[4.0.2]: https://github.com/phalcon-kit/app/compare/4.0.1...4.0.2
[2.0.6]: https://github.com/phalcon-kit/app/compare/2.0.5...2.0.6
[2.0.5]: https://github.com/phalcon-kit/app/compare/2.0.4...2.0.5
[2.0.4]: https://github.com/phalcon-kit/app/compare/2.0.3...2.0.4
[2.0.3]: https://github.com/phalcon-kit/app/compare/2.0.2...2.0.3
[2.0.2]: https://github.com/phalcon-kit/app/compare/2.0.1...2.0.2
[2.0.1]: https://github.com/phalcon-kit/app/compare/2.0.0...2.0.1
[2.0.0]: https://github.com/phalcon-kit/app/compare/1.0.0...2.0.0
[1.0.0]: https://github.com/phalcon-kit/app/releases/tag/1.0.0
