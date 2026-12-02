---
paths:
  - composer.lock
---

# Composer Lock

## Refresh composer.lock when a Composer release changes its hash
Composer is not pinned. The Sail image keeps the version it was built with, and the deploy runs `composer qa` in that same image, so the deploy validates the lock with the Composer that wrote it; the server's `composer install` only warns about a stale hash. A Composer minor can change how the lock's content-hash is computed (2.11 started hashing config.policy). After `sail build` brings in such a release, `composer validate` in `composer qa` fails on a lock nobody touched: run `composer update --lock` and commit the lock on its own; the locked packages and references must not change.

## Run Rector and PHPStan uncached after a tooling update
`qa:fast` runs Rector and PHPStan with their caches, so unchanged files are not re-analysed and a broken tool upgrade still passes locally. `composer qa` in CI runs them uncached. When a lock change touches rector/rector, phpstan/*, larastan or driftingly/rector-laravel, also run `./vendor/bin/rector process --dry-run --clear-cache` and `./vendor/bin/phpstan clear-result-cache && ./vendor/bin/phpstan analyse`. Rector ships its own copy of phpstan/phpdoc-parser and loads it before vendor's, so a newer PHPStan can require a newer Rector (2.8.4 for PHPStan 2.3.5).
