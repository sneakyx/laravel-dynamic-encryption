# Changelog

This project adheres to [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.7.1] - 2026-12-15
### Removed
- Laravel 10 compatibility
- AGENTS.md with code guidelines
### Added
- Laravel 13 compatibility
### Changed
- Compatibility section in README.md
- Minimum PHP-Version to 8.2
- pinted with new laravel pint rules

## [0.6.0] - 2026-03-03
### Added
- New `EncryptedNullableJsonCast` for encrypted nullable JSON/Arrays.
- Common encryption logic extracted to `EncryptionCastSupport` trait.

### Changed
- Refactored `EncryptedNullableCast` to use `EncryptionCastSupport` trait.

## [0.5.2] - 2026-02-23
### Fixed
- `dynamic-encrypter:migrate-legacy`: command was broken

## [0.5.1] - 2026-02-23
### Changed
- Rotate command is now interactive: prompts for old/new password via secret() (default for "old" = cache password), shows a summary (models, dry-run) before write access, and requires explicit confirmation.
- Dry-run performs no write access, but reports all planned changes.
- After successful rotation, the new password is saved in the cache if it differs, and a clear instruction to update the external "cache source" is printed.
- Removed Salt/Pepper rotation from the Rotate command.

### Removed
- Full removal of all hints/features related to `old_password` (code, config, documentation). Specifically removed: `DYNAMIC_ENCRYPTION_ARRAY_OLD_KEY` and JSON key `old_password` in examples.

### Fixed
- `EncryptedNullableCast`: Fixed validation for legacy ciphertexts (base64 decoding of the full payload).
- `dynamic-encrypter:migrate-legacy`: Standardized output ("Updated X records for <Model> ...") and adjusted behavior: legacy values only receive the prefix (no re-encrypt), making it deterministic and safe for migration runs.

## [0.5.0] - 2026-02-20
### Changed
- **Breaking:** Renamed command `dynamic-encrypter:add-prefix` to `dynamic-encrypter:migrate-legacy`.
- The command no longer just adds a prefix. It now fully re-encrypts legacy values: decrypts with candidate keys, then re-encrypts with the current encrypter and adds the versioned prefix.
- By default, the command tries multiple decryption strategies automatically:
  - Current KDF password + current salt
  - Current KDF password + empty salt (for environments that had no `DYNAMIC_ENCRYPTION_SALT` configured)
  - Laravel `APP_KEY`
  - Old password from cache (if available)
- Individual strategies can be skipped with `--skip-app-key` and `--skip-no-salt`.

### Added
- New `--debug-first` flag: stops at the first failed record and prints detailed diagnostic info (payload structure, all tried encrypters with their error messages).
- New `--old-password`, `--old-salt`, `--old-kdf-iters` flags for explicitly providing legacy KDF parameters.
- New `--skip-app-key` and `--skip-no-salt` flags to disable specific fallback strategies.

### Removed
- The old `dynamic-encrypter:add-prefix` command (replaced by `migrate-legacy`).

## [0.4.0] - 2026-02-20
### Changed
- **Breaking:** Removed `DynamicEncryptable` trait. Use `EncryptedNullableCast` in `$casts` instead.
- The cast now handles legacy encrypted values (without prefix) automatically.
- Updated `AddEncryptionPrefix` command to work without the trait.

### Deprecated
- The `$encryptable` property is deprecated. Migrate to casts.

### Fixed
- Prevent double-encryption when migrating legacy data.

## [0.3.1] - 2026-02-19
### Changed
- Refactored `DynamicEncryptable` trait to use only Cast-based field detection
- `bootDynamicEncryptable()` now uses `getEncryptableAttributes()` internally instead of `$encryptable` property

### Deprecated
- The `$encryptable` array property is now deprecated. Use Casts with `EncryptedNullableCast::class` instead.
- Models using `$encryptable` will trigger a deprecation warning in logs.
- Migration guide added to README.md


## [0.3.0] - 2026-02-19
### Changed
- [BREAKING] Renamed all artisan commands from `encrypt:*` to `dynamic-encrypter:*` for better clarity and consistency
  - `encrypt:rotate` → `dynamic-encrypter:rotate`
  - `encrypt:encrypt` → `dynamic-encrypter:encrypt`
  - `encrypt:decrypt` → `dynamic-encrypter:decrypt`
  - `encrypt:add-prefix` → `dynamic-encrypter:add-prefix`
### Fixed
- rotate keys depended on trait and cast, no extra array necessary

## [0.2.5] - 2026-02-17
### Fixed
- Pinting

## [0.2.4] - 2026-02-17
### Added
- New artisan command `encrypt:decrypt` to decrypt encrypted fields of specified/all models and store plaintext in DB (supports --model, --field, --all, --dry-run).
- New artisan command `encrypt:encrypt` to encrypt any still-plaintext values for specified/all models in one go (supports --model, --field, --all, --dry-run).
- Documentation for both commands (README.md).
- Added `encrypt:add-prefix` command to migrate legacy encrypted data (without prefix) to the new versioned prefix format.
- Added documentation about data prefixing and migration to README.md.

## [0.2.3] - 2026-01-06
### Fixed
- version mismatch check in composer.json

## [0.2.2] - 2026-01-06
### Added
- Translation for not-encryptable attributes

## [0.2.1] - 2026-01-06
### Changed
- docu in dynamic-encryption.php corrected
- EncryptedNullableCast returns really the raw value from table (with prefix) - to avoid misunderstandings

## [0.2.0] - 2026-01-05
### Added
- Versioned data prefixes (default: `dynenc:v1:`) to reliably distinguish between legacy plaintext and encrypted ciphertext.
- Configuration option `dynamic-encryption.prefix`.

### Changed
- [BREAKING] The cast now expects a prefix to attempt decryption. Data without a prefix is treated as plaintext.

## [0.1.4] - 2025-12-04
### Added
- it is now possible to return null, LockedEncryptedValue or the plain string from the cast method.

### Added
- Trait for encrypting data attributes for tests.

## [0.1.3] - 2025-12-02
### Changed
- Removed the idea of using APP_KEY as a data decryption fallback for DATA decryption.

## [0.1.2] - 2025-11-14
### Changed
- Documentation updates (README, docs/*): the text was in german language.

## [0.1.1] - 2025-11-14
### Added
- EncryptedNullableCast that safely returns a LockedEncryptedValue when the decryption key is not available (Variante A behavior).
- LockedEncryptedValue value object to represent a locked/undecryptable attribute without throwing exceptions.
- Unit test CastLockedTest to ensure cast returns a LockedEncryptedValue when the bundle/key is missing.

### Changed
- Removed the idea of using APP_KEY as a data decryption fallback for DATA decryption. When the dynamic key bundle is missing, model attributes using the provided cast will no longer throw or try a wrong key; they will resolve to a LockedEncryptedValue instead.


### Fixed
- Clarified configuration examples and environment variables in README.

### Security
- Reduced risk of silent mis-decryption by eliminating the APP_KEY fallback path for data reads.

## [0.1.0] - 2025-11-14
### Added
- First public release of `sneakyx/laravel-dynamic-encryption`.
- Replacement of Laravel's default Encrypter with a dynamic encrypter that pulls the key/password at runtime from cache or database.
- KDF support (PBKDF2, Argon2id) including salt handling via `.env`.
- `DynamicEncryptable` trait for transparent field encryption in Eloquent models.
- CLI command `encrypt:rotate` for key rotation in batches.
- Configuration file `config/dynamic-encryption.php` and auto-discovery via service provider.
- Tests using `orchestra/testbench` and example configuration.

[Unreleased]: https://github.com/sneakyx/laravel-dynamic-encryption/compare/v0.5.0...HEAD
[0.5.0]: https://github.com/sneakyx/laravel-dynamic-encryption/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/sneakyx/laravel-dynamic-encryption/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/sneakyx/laravel-dynamic-encryption/compare/v0.2.5...v0.3.0
[0.2.5]: https://github.com/sneakyx/laravel-dynamic-encryption/compare/v0.1.2...v0.2.5
[0.1.2]: https://github.com/sneakyx/laravel-dynamic-encryption/compare/v0.1.0...v0.1.2
[0.1.0]: https://github.com/sneakyx/laravel-dynamic-encryption/releases/tag/v0.1.0
