# Laravel Dynamic Encryption Package - Development Guidelines

This document outlines the coding standards, practices, and guidelines for contributing to the **sneakyx/laravel-dynamic-encryption** package.

## Environment Requirements

| Component | Version | Notes |
|-----------|---------|-------|
| PHP | >= 8.2 | Required by Laravel 13 |
| Laravel | 11.x, 12.x, 13.x | Currently supported versions |
| Composer | >= 2.5 | For dependency management |

> **Note:** Laravel 10 support has been dropped. Minimum supported version is Laravel 11.

## Code Style & Formatting

### PHP Code Style
- Follow **PSR-12** coding standard
- Use **Laravel Pint** for code formatting (configured in root project)
- Run `composer run pint` or `./vendor/bin/pint` to format code

### Key Style Rules
```php
// Use type hints for parameters and return types
public function encrypt(string $value): string

// Use declared strict types
declare(strict_types=1);

// Use single quotes for strings
$key = 'password';

// Use array syntax for arrays
$config = ['key' => 'value'];

// Use null coalescing operator
$value = $input ?? 'default';

// Use spaces around operators
$sum = $a + $b;

// No trailing commas in single-line arrays
$array = ['a', 'b', 'c'];

// Use trailing commas in multi-line arrays
$array = [
    'a',
    'b',
    'c',
];
```

### Class & Method Structure
- Use **PascalCase** for class names
- Use **camelCase** for method and variable names
- Use **snake_case** for configuration keys and environment variables
- Prefix internal methods with `_` if they should not be part of the public API
- Keep methods focused on a single responsibility
- Aim for methods under 50 lines of code

## Testing

### Test Requirements
- All new features **must** have corresponding tests
- All bug fixes **must** have tests that reproduce and verify the fix
- Maintain test coverage above existing levels
- Tests should be fast and isolated

### Test Structure
```php
// Use PHPUnit
namespace Sneakyx\LaravelDynamicEncryption\Tests;

use Illuminate\Foundation\Testing\TestCase;
use Sneakyx\LaravelDynamicEncryption\Testing\DynamicEncryptionTestLoader;

class ExampleTest extends TestCase
{
    use DynamicEncryptionTestLoader;

    protected function setUp(): void
    {
        parent::setUp();
        $this->initializeDynamicEncryptionKeyForTests();
    }

    public function test_it_encodes_a_value(): void
    {
        // Test implementation
    }
}
```

### Running Tests
```bash
# Run all tests
composer test

# Run specific test file
./vendor/bin/phpunit tests/Feature/EncryptionTest.php

# Run with coverage
./vendor/bin/phpunit --coverage-text
```

### Test Naming Conventions
- Use `test_` prefix for test methods
- Use `it_` or `should_` for descriptive test names
- Example: `test_it_encodes_a_value()`, `test_should_throw_exception_when_key_is_missing()`

## Static Analysis

### PHPStan
Run static analysis to catch potential bugs:
```bash
# Level 9 is recommended
./vendor/bin/phpstan analyse src/ --level=9
```

### PHPMD (Mess Detector)
```bash
./vendor/bin/phpmd src/ text phpmd.xml
```

## Documentation

### Code Documentation
- Use **PHPDoc** blocks for all public methods
- Document parameters, return types, and exceptions
- Include examples where helpful

```php
/**
 * Encrypt a value using dynamic encryption key.
 *
 * @param string $value The value to encrypt
 * @param bool $serialize Whether to serialize the value first
 * @return string The encrypted value with prefix
 * @throws \RuntimeException When encryption key is not available
 */
public function encrypt(string $value, bool $serialize = false): string
{
    // Implementation
}
```

### Markdown Documentation
- Keep `README.md` up to date with features and usage examples
- Update `CHANGELOG.md` for every release (follow [Keep a Changelog](https://keepachangelog.com/))
- Use clear, concise language
- Include code examples for all public APIs

## Git & Version Control

### Branching Strategy
- **`main`** - Stable releases only (protected)
- **`develop`** - Integration branch for features (if exists)
- **`feature/*`** - New features (branch from main/develop)
- **`fix/*`** - Bug fixes (branch from main/develop)
- **`release/*`** - Release preparation

### Commit Messages
Follow [Conventional Commits](https://www.conventionalcommits.org/) format:
```
type(scope): description

[optional body]

[optional footer]
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`

Examples:
```bash
feat(encryption): add support for Argon2id KDF
fix(decryption): handle missing key gracefully
docs(readme): update installation instructions
test: add encryption cast tests
chore: update composer dependencies
```

### Semantic Versioning
Follow **SemVer 2.0.0**:
- **`MAJOR`** - Breaking changes, API changes
- **`MINOR`** - New backwards-compatible features
- **`PATCH`** - Backwards-compatible bug fixes

## Pull Requests

### PR Requirements
1. **Title**: Clear and descriptive
2. **Description**: Explain what and why (not just what)
3. **Tests**: All tests must pass
4. **Code Style**: Code must be properly formatted
5. **Documentation**: Update docs if API changes
6. **Changelog**: Add entry to `CHANGELOG.md` under `[Unreleased]`

### PR Template
```markdown
## What does this PR do?

[Description of changes]

## Why is this needed?

[Explanation of the problem/feature]

## Related Issues

Fixes #123

## Checklist
- [ ] All tests pass
- [ ] Code follows PSR-12 standards
- [ ] Documentation updated
- [ ] Changelog entry added
```

## Security

### Security Considerations
- **Never** log encryption keys or passwords
- **Never** expose sensitive data in error messages
- Use secure random generation for salts and IVs
- Validate all inputs before processing
- Use constant-time comparisons for security-sensitive operations

### Reporting Security Issues
- **Do not** report security vulnerabilities in public issues
- Email security concerns to: security@rothaarsystems.de
- Include steps to reproduce the vulnerability
- Allow reasonable time for fix before public disclosure

## Package-Specific Guidelines

### Encryption Implementation
- Always use authenticated encryption (AES-GCM or AES-CBC with MAC)
- Use proper key derivation (PBKDF2, Argon2id)
- Never use ECB mode
- Ensure proper initialization vectors (IVs) are used
- Keys must be the correct length for the cipher (16 or 32 bytes)

### Configuration
- Use Laravel's config system with sensible defaults
- Allow all security parameters to be configured via `.env`
- Validate configuration values
- Provide clear error messages for misconfiguration

### Compatibility
- Support Laravel 11, 12, and 13
- Test with all supported Laravel versions in CI
- Handle framework differences gracefully
- Document version-specific behaviors

### Error Handling
- Use custom exceptions for package-specific errors
- Provide clear, actionable error messages
- Never expose sensitive information in errors
- Use Laravel's exception handling where appropriate

## Development Workflow

### Local Development
```bash
# Install dependencies
composer install

# Run tests
composer test

# Format code
composer run pint

# Run static analysis
./vendor/bin/phpstan analyse src/ --level=9
```

### Monorepo Development
When developing in the main monorepo:
```bash
# Update autoloading
composer dump-autoload

# Run package tests only
cd packages/only-local/laravel-dynamic-encryption
composer test
```

## Dependencies

### Adding Dependencies
- Minimize dependencies - only add what's absolutely necessary
- Prefer Laravel framework components over third-party packages
- Use stable, well-maintained packages
- Document why a dependency is needed

### Updating Dependencies
- Test thoroughly before updating major dependencies
- Check for breaking changes in release notes
- Update one dependency at a time when possible
- Verify all tests pass after updates

## File Structure

```
packages/only-local/laravel-dynamic-encryption/
├── src/
│   ├── Casts/                  # Eloquent casts
│   ├── Commands/               # Artisan commands
│   ├── Config/                 # Configuration classes
│   ├── Exceptions/             # Package exceptions
│   ├── Providers/              # Service providers
│   ├── Services/               # Core services
│   ├── Testing/                # Test helpers
│   ├── Traits/                 # (Legacy) Traits
│   └── Values/                 # Value objects
├── config/
│   └── dynamic-encryption.php # Package configuration
├── database/
│   └── migrations/             # Database migrations (if any)
├── tests/
│   ├── Feature/                # Feature tests
│   ├── Unit/                   # Unit tests
│   └── TestCase.php            # Base test case
├── docs/                       # Documentation
├── composer.json
├── README.md
└── CHANGELOG.md
```

## Best Practices

### Coding
1. **Keep it simple** - Prefer clear, readable code over clever code
2. **Single Responsibility** - Each class/method should do one thing well
3. **Fail fast** - Validate inputs early, fail with clear errors
4. **Immutable** - Prefer immutable objects where possible
5. **Type safety** - Use PHP's type system extensively
6. **Dependency Injection** - Pass dependencies, don't use global state

### Performance
1. Cache expensive operations
2. Minimize database queries (use eager loading)
3. Avoid N+1 problems
4. Use lazy loading appropriately
5. Profile before optimizing

### Security
1. Never trust user input - always validate and sanitize
2. Use prepared statements for database queries
3. Escape output when displaying user data
4. Use HTTPS for all encryption-related operations
5. Keep secrets out of code and version control

## Resources

- [Laravel Documentation](https://laravel.com/docs)
- [PHP Documentation](https://www.php.net/manual)
- [PSR Standards](https://www.php-fig.org/psr/)
- [Semantic Versioning](https://semver.org/)
- [Keep a Changelog](https://keepachangelog.com/)
- [Conventional Commits](https://www.conventionalcommits.org/)

---

**Maintainer:** Andre Scholz (info@rothaarsystems.de)  
**Package:** [sneakyx/laravel-dynamic-encryption](https://github.com/sneakyx/laravel-dynamic-encryption)  
**License:** MIT
