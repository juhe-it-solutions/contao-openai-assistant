# CI/CD Pipeline

The GitHub Actions workflows are intentionally small and mirror the local development commands.

## CI

`.github/workflows/ci.yml` runs on code changes to `main`, `develop` and `2.x`, and on pull requests to `main` and `2.x`. Documentation-only changes are ignored. It checks:

- Composer metadata
- PHP syntax in `src/`, `tests/` and `contao/` (PHP 8.2)
- ECS code style
- PHPStan level 5
- PHPUnit on Contao 5.3 with PHP 8.2, Contao 5.7 with PHP 8.3, and Contao 5.7 with PHP 8.6
- Composer audit on Contao 5.3 with PHP 8.2 and Contao 5.7 with PHP 8.3

To add a new PHP version, see [Testing a new PHP version](testing-a-new-php-version.md).

## Release

`.github/workflows/release.yml` runs on `v*` tags. It repeats the quality checks and creates a GitHub release.

## Configuration

- `ecs.php` defines the Contao ECS rules and paths.
- `phpstan.neon` defines static-analysis paths, level and project-specific ignores.
- `.gitattributes` export-ignores CI/development files that should not be shipped in Composer archives.
