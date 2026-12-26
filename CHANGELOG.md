# Changelog

All notable changes to `laranail/enumerator` are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.1] - 2026-12-25

### Changed

- The package's author address is now the community inbox, `opensource@simtabi.com`.
- The issue form's security link now goes to `security@simtabi.com`, the disclosure address.
- The migration creates its tables only when they are missing, so running it twice, or on a database that
  already has them, is safe. File names are unchanged, so nothing runs again.

### Fixed

- The README sent vulnerability reports to `opensource@simtabi.com`, the community inbox. It now names
  `security@simtabi.com`, the dedicated disclosure address.

## [0.1.0] - 2026-08-15

### Added

- **Views and translations also answer to `laranail/enumerator::`**, the composer package name,
  over the same files as `laranail-enumerator::`, which stays for Blade tags and existing hosts.
  Registered locally rather than through `laranail/package-tools`' `NamespaceForms::mirror()`:
  package-tools requires PHP `^8.4.1`, and this package stays on `^8.3`.
- `illuminate/translation` is declared in `require`; the provider now uses its `Translator`
  directly, and it had only arrived through `illuminate/validation`.

### Fixed

- **`expect()->toHaveBit()` now asserts the case is `Bitwise` before consulting the mask.** A
  `UnitEnum` that does not implement the contract carries no `#[Bit]` attribute and can never be
  in a `Bitmask`, so the expectation should fail rather than reach `Bitmask::has()` with a case
  the mask cannot key on. larastan 3.11 is what surfaced it — 3.10 accepted the widened
  `UnitEnum` where the generic wants `Bitwise&UnitEnum`.

### Changed

- The local copy of package-tools' credential scanner now declares itself (`@credential-guard-copy
  reason=php-floor-below-package-tools mirrors=0.1.10`), so package-tools' scheduled
  `verify-credential-guard-copies.py` can fail it when the rules move on or the reason stops
  holding.
- **A guard now keeps literal credentials out of the tests**, and every generated credential's
  purpose a single word. `tests/Architecture/NoLiteralCredentialsTest.php` is a local copy of
  `laranail/package-tools` v0.1.10's `CredentialLiterals` rules, not a dependency: package-tools
  requires PHP `^8.4.1`, and this package stays on `^8.3`.
- **Breaking.** The Livewire browser event is now `laranail-enumerator.transitioned` (was the
  bare `enumerator.transitioned`) — browser event names share one global namespace, and a bare
  slug is a silent collision with any sibling. JS listeners update one string:
  `Livewire.on('laranail-enumerator.transitioned', …)`.

### Removed

- **The generic command aliases.** `make:enumerator`, `enumerator:cache`, `enumerator:cache:clear`,
  `enumerator:annotate`, `enumerator:export` and `enumerator:ide-helper` are gone; the
  `laranail::enumerator.*` names they shadowed are the only ones now.

  Artisan's registry is a flat map, so those aliases handed back exactly the collision the
  namespaced names exist to prevent — and made the convention decorative, since the short name is
  the one anybody would actually type. `make:enumerator` was the worst of them: it colonised
  Laravel's own `make:` namespace, where a future framework generator or another package would
  simply have replaced it.

### Changed

- **The config key is `laranail.enumerator`,** published to `config/laranail/enumerator.php`. Every
  read moves with it — `config('enumerator.cache.driver')` is now
  `config('laranail.enumerator.cache.driver')`. Laravel's config repository is a flat map and
  `enumerator` is a name an application could plausibly use for its own file.

- **Publish tags are vendor-scoped:** `enumerator-config` → `laranail::enumerator-config`, and the
  same for `-lang`, `-views`, `-stubs`, `-migrations`, `-js` and `-presets`.

- **`rector/rector` moved from `suggest` to `require-dev`.** The migration rules
  were previously unrunnable in this package's own suite, which is why the two
  existing ones assert their shape rather than their output. The new rule is
  covered by a test that runs the codemod through the Rector binary over a
  fixture and reads the transformed file.

### Fixed

- **`SupportsNamespacedNames` read `$commandAliases` without declaring it.** Any command that used
  the trait without declaring the property died with `Undefined property` the moment Laravel built
  it — a trait that requires an undeclared property of its user is a trap, and the failure lands at
  boot rather than at the call site. It is declared on the trait now, defaulting to empty; a command
  wanting aliases still declares its own list and overrides it.

- **Published translations went to the wrong directory.** The namespace registered is
  `laranail-enumerator` but the publish target was `lang/vendor/enumerator`, and Laravel looks for
  overrides under `lang/vendor/{namespace}` — so every published translation was silently ignored
  while the packaged default kept answering. Stubs moved the same way, to
  `resources/stubs/laranail-enumerator`.

- Guarded by `tests/Feature/NamingConventionTest.php`, which reads the console kernel, the config
  repository, `Lang::getLoader()->namespaces()`, the view finder and
  `ServiceProvider::publishableGroups()` on a booted app.

- **`HasOrder::compareTo()` sorted an unorderable case first instead of last.**
  It read a foreign case's position as `(int) $other->getOrder()`, and
  `(int) null` is 0 — so an enum whose `getOrder()` could not answer sorted
  before everything, the opposite of the documented default that a case with no
  order sorts last (`PHP_INT_MAX`). It now narrows with `is_int()` and falls
  back to the `#[Order]` attribute.

  `method_exists()` proves the method is callable and says nothing about what it
  returns, which is also why this showed up as 25 identical `cast.int` entries
  in the PHPStan baseline — one per enum using the trait. Fixing the trait
  cleared all of them.

### Added

- **`Presets\Enums\AlertTypeEnum`** — the twenty-seventh preset: the styling of a
  flash message or inline notice (`default`, `primary`, `success`, `info`,
  `warning`, `error`, `mono`).

  Distinct from `SeverityEnum`, which classifies a log record on the RFC 5424
  scale — `Primary` and `Mono` are not severities and nothing here maps to a
  syslog level.

  Migrated from a class-constant enum in a consuming application, where a public
  `Request::alert($message, string $type)` macro passed arbitrary strings to
  `new AlertType($type)`. Its `icon()` was a `match` with no default arm, so any
  value outside the seven constants threw `UnhandledMatchError` from a helper
  whose only job was showing the user a message. As a native enum that failure
  mode does not exist rather than being patched.

  `color()` and `->value` deliberately differ for two cases: the backing values
  are the CSS tokens a front end already uses (`default`, `mono`), while
  `color()` answers with this package's palette (`secondary`, `ghost`).

- **`Rector\RectorClassConstEnumToEnumerator`** — a third migration codemod, for
  the class-constant enum base an application invented for itself rather than a
  named vendor package. Configurable with the base classes to match, and it does
  nothing until told.

  Unlike the other two rules it rebases onto `AbstractEnumeratorClass` rather
  than flipping to a native enum, because a class-constant enum's cases **are**
  string constants and its methods are full of
  `match ($this->value) { self::ACTIVE => … }`. Promoting `self::ACTIVE` to an
  enum case would leave the class compiling, the suite running, and every one of
  those comparisons silently falling to its default.

  It rewrites `extends`, turns `$this->value` into `$this->getValue()` — not
  cosmetic, since `$value` is private on the new base, so a missed one is a fatal
  error rather than a type error — renames `from`/`of` → `fromValue` and
  `tryFrom` → `tryFromValue`, and drops `$langPath` rather than guessing a
  translation mapping it cannot see.

- **Translation support on the class-constant path.** `HasClassEnumBehavior`
  now composes `IsTranslatable`, so an `AbstractEnumeratorClass` subclass
  implementing `Contracts\Translatable` resolves `label()`, `description()`,
  `help()` and `placeholder()` through the translator.

  This closes a gap that bit exactly the enums the class-const path exists for.
  `AbstractEnumeratorClass` is the documented migration target for legacy
  class-constant enums, and those are precisely the ones already carrying a
  translation namespace — but only native enums got `IsTranslatable`, through
  `BehaviorCore`. Migrating onto the class-const path therefore downgraded every
  translated label to a humanised case name: nothing errored, the strings just
  changed and the existing lang files went quietly unused.

  `IsTranslatable`'s `caseKey()` and `caseName()` were written for native enums
  and read `->value` and `->name` as properties. On a class-const enum the
  backing property is private, so those were undefined-property reads; both now
  dispatch on the shape and use `getValue()`/`getKey()`.

  An enum with no translations registered is unaffected — the fallback chain
  still ends at the `#[Label]` attribute and then the humaniser.

Initial public release.

[Unreleased]: https://github.com/laranail/enumerator/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/laranail/enumerator/compare/v0.1.0...v0.1.1
