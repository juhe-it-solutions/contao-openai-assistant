# Testing a new PHP version

How to check this extension against a new PHP release before claiming support for it. This
copy describes the **main (3.x)** line (Contao 6, PHPUnit 12). Replace `8.6` with the
version under test.

## 1. Read the official change log

Check the code against the official notes, not blog summaries:

- `UPGRADING` from the release tag, for example
  `https://raw.githubusercontent.com/php/php-src/php-8.6.0/UPGRADING`. The relevant sections are
  1 (backward incompatible changes), 4 (deprecations), 5 (changed functions), 11 (INI) and
  13 (other changes).
- `NEWS` from the release branch, for example
  `https://raw.githubusercontent.com/php/php-src/PHP-8.6/NEWS`.
- The deprecations RFC of that version, for example `https://wiki.php.net/rfc/deprecations_php_8_6`.

Search `src/`, `contao/`, `config/` and `public/` for every function, class and language feature
named there. Lint and tests do not catch behaviour changes in functions that our tests mock away.

## 2. Build a test image

Use the official Docker image of the new version. PHPUnit needs `mbstring`, Contao 6 needs `gd`:

```Dockerfile
FROM php:8.6-cli
RUN apt-get update && apt-get install -y --no-install-recommends libonig-dev libicu-dev libzip-dev libpng-dev libjpeg62-turbo-dev libwebp-dev libfreetype-dev \
 && docker-php-ext-configure gd --with-jpeg --with-webp --with-freetype \
 && docker-php-ext-install -j"$(nproc)" mbstring intl zip pdo_mysql gd \
 && rm -rf /var/lib/apt/lists/*
```

```bash
docker build -t oai-php-test <folder-with-the-Dockerfile>
```

## 3. Resolve dependencies on the new version

Use a separate worktree, so the `vendor/` of your normal checkout stays untouched, and run
Composer inside the container, so it picks package versions for the new PHP version:

```bash
git worktree add <scratch>/lane <branch>
docker run --rm --user "$(id -u):$(id -g)" -e HOME=/tmp -e COMPOSER_CACHE_DIR=/cache \
  -v "$HOME/.cache/composer":/cache -v "$(command -v composer)":/usr/local/bin/composer:ro \
  -v <scratch>/lane:/app -w /app oai-php-test composer update --no-interaction --no-scripts
```

Composer itself may print deprecation notices on a new PHP version; they come from Composer,
not from this extension.

## 4. Lint, PHPStan and PHPUnit with every deprecation reported

Lint every PHP file. Compile-time deprecations (for example `return` in `finally`, reserved names)
only show up here:

```bash
docker run --rm -v <scratch>/lane:/app:ro -w /app oai-php-test sh -c \
  'for f in $(find src tests contao config -name "*.php"); do php -d error_reporting=-1 -l "$f" | grep -v "^No syntax errors"; done'
docker run --rm -e HOME=/tmp -v <scratch>/lane:/app -w /app oai-php-test \
  php -d memory_limit=1G vendor/bin/phpstan analyse src/ --level=5
```

The lint loop prints nothing when every file is clean (its exit code is then 1, from `grep`).

Run PHPUnit with a stricter configuration than `phpunit.xml.dist`, saved outside the worktree
(for example `<cfg>/phpunit-strict.xml`):

```xml
<phpunit bootstrap="/app/vendor/autoload.php" cacheDirectory="/tmp/phpunit-cache"
         displayDetailsOnTestsThatTriggerDeprecations="true"
         displayDetailsOnTestsThatTriggerErrors="true"
         displayDetailsOnTestsThatTriggerNotices="true"
         displayDetailsOnTestsThatTriggerWarnings="true"
         displayDetailsOnPhpunitDeprecations="true"
         failOnDeprecation="true" failOnNotice="true" failOnWarning="true">
    <testsuites><testsuite name="unit"><directory>/app/tests</directory></testsuite></testsuites>
    <source ignoreIndirectDeprecations="false"><include><directory>/app/src</directory></include></source>
</phpunit>
```

`ignoreIndirectDeprecations="false"` also reports deprecations that our code triggers inside vendor code.

```bash
docker run --rm --user "$(id -u):$(id -g)" -v <scratch>/lane:/app -v <cfg>:/cfg:ro -w /app oai-php-test \
  php -d error_reporting=-1 vendor/bin/phpunit -c /cfg/phpunit-strict.xml
git worktree remove --force <scratch>/lane
```

Pitfalls:

- `--log-events-text /dev/stdout` does not work inside the container; write the event log to a
  mounted file.
- `git archive` leaves out `tests/`, `phpstan.neon` and the other export-ignored files; use a
  worktree.

## 5. Add the version to CI

Add the new version to the PHPUnit matrix in `.github/workflows/ci.yml` (see
[CI/CD Pipeline](ci-cd-pipeline.md)) and update "tested up to" in `README.md` and
[Requirements](../requirements.md).

## Last check: PHP 8.6.1 (19.12.2026)

Result: no code change needed.

- main at `c9b6a34`, Contao core-bundle 6.0.9, Symfony 8.2.2, PHPUnit 12.5.50: 134 files lint clean, PHPStan level 5 clean, 663/663 tests pass, `composer audit` clean. No PHP deprecations. The 410 "PHPUnit Notices" (mocks without expectations) are the known baseline from PHP 8.5. One Contao deprecation, not PHP related: `VectorStoreAutoUpdateController` extends `Contao\CoreBundle\Controller\AbstractBackendController`, deprecated since Contao 5.7 and removed in Contao 7; the replacement is `Contao\CoreBundle\Controller\Backend\AbstractBackendController`.
- 2.x (Contao 5.3/5.7) at `27015d4`: 655/655 tests pass on PHP 8.6.1.
- Not covered: a live Contao installation on PHP 8.6 (the unit tests mock the database and HTTP).
