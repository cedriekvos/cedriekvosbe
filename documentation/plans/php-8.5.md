# Plan: PHP 8.4 to 8.5

Status: proposed, 2026-12-03. Nothing below is done yet.

The project runs PHP 8.4 in three places: the Sail image, where development,
`composer qa` and the deploy build run; the production server at Level27; and
the `composer.json` constraint that ties the two together. This plan moves all
three to 8.5 without a moment where production runs a PHP its lock does not
allow.

## What was checked

On 2026-12-03, with Sail on PHP 8.4.27:

- **Packages.** `composer why-not php 8.5.0` names two blockers: the root
  constraint `"php": "8.4.*"` and `cedriekvos/laravel-composer-audit` 1.1.0,
  which also requires `8.4.*`. Every other locked package allows 8.5.
- **Code.** Rector with the PHP 8.5 set (`withPhpSets(php85: true)`) changes
  nothing under `app/`. PHPStan at `phpVersion: 80500` reports no errors. A
  search of `app/`, `tests/`, `config/`, `routes/`, `database/`, `bootstrap/`
  and `documentation/tools/` finds none of the constructs 8.5 deprecates:
  backtick shell calls, `(boolean)`, `(integer)`, `(double)` and `(binary)`
  casts, `case` labels ending in `;`, `setAccessible()`, or the no-op
  `curl_close()`, `finfo_close()`, `imagedestroy()` and `xml_parser_free()`.
- **Sail.** Laravel Sail 1.69.0 ships an 8.5 runtime that is the same file as
  its 8.4 runtime apart from the version number. Our `docker/8.4/` is an older
  copy with local changes: the Ondřej PPA in place of packages.sury.org, the
  older NodeSource setup, `python3-yaml` and `tmux`, and the Claude Code
  install at the end.
- **Production.** Production needs, besides PHP itself, the extensions dom,
  fileinfo, filter, hash, iconv, json, libxml, openssl, pcre, session and
  tokenizer (`composer check-platform-reqs --no-dev --lock`). ctype and
  mbstring come from polyfills. The deploy keeps the server's
  `database/database.sqlite`, so production most likely uses SQLite and needs
  pdo_sqlite as well. The Composer audit runs every hour through the scheduler,
  with the `composer` on the server's `PATH`, so the cron's PHP matters too.

Rerun these checks before you start, because the lock moves between now and
then.

### Every place that names 8.4

| File | What |
|---|---|
| `composer.json` | `"php": "8.4.*"` |
| `compose.yaml` | build context `./docker/8.4` and image `sail-8.4/app` |
| `docker/8.4/Dockerfile` | 25 `php8.4-*` packages, `setcap` on `/usr/bin/php8.4`, `php.ini` copied to `/etc/php/8.4/cli/conf.d/` |
| `README.md` | "Built on PHP 8.4", "PHP 8.4 with Composer", `docker/8.4/` |
| `bin/deploy` (local, gitignored) | `DEPLOY_IMAGE` default `sail-8.4/app`; the server check accepts only `80400 <= PHP_VERSION_ID < 80500` |

ADR 0008 says "PHP 8.4" too. It records the state when the decision was made
and stays as it is.

## Why the constraint passes through `8.4.* || 8.5.*`

`composer install` on the server refuses a lock whose PHP constraint excludes
the running PHP. A switch straight from `8.4.*` to `8.5.*` therefore needs the
server's PHP and the deploy to change at the same moment, and going back to 8.4
needs another deploy. With a constraint that allows both:

- the server can move to 8.5 in the Level27 panel while the deployed code
  already accepts it;
- going back is one setting in the panel, with no deploy;
- development can move to 8.5 before or after production, in any order.

The `8.4.*` style stays: the project names each PHP minor it has tested
instead of `^8.4`, which would also accept an 8.6 that nobody has run yet.

## Who does what

Claude Code runs inside the Sail container. It edits the repository and runs
Composer and the QA there. The user does everything on the host:

- building and restarting the image, which ends the Claude session in it (the
  `sail-home` volume keeps `~/.claude`, so the next session finds its memory);
- `git push`;
- `./bin/deploy`;
- the Level27 panel and SSH.

## What happens to the code

### Until phase 5, the code must run on 8.4 as well

While the constraint allows both versions, both run the code: production stays
on 8.4 until phase 4, and from phase 3 on Sail runs 8.5. So until phase 5, use
no syntax or function that is new in 8.5: the pipe operator `|>`, `clone()`
with new property values, `final` on promoted properties, `array_first()`,
`array_last()`, the `Uri\` classes. Once Sail runs 8.5, `composer qa` there no
longer catches them, and the deploy's QA does not either, because it runs in
that same image. Code like that passes every gate and then fails on the
server.

Rector does not add 8.5 code on its own in this period:
`withPhpSets()` follows the lowest PHP the constraint allows, which is still
8.4. Keep the time between phase 3 and phase 4 short anyway.

### Required changes: none found

The checks above find nothing in our code that 8.5 removes or deprecates.
`tests/` and `documentation/tools/` are included in the search, not only
`app/`. What a static search misses shows up in phase 3, as deprecation
messages in the tests and in the log:

- **From our own code:** fix it on the light track. Under `app/`, follow the
  `feature-development` skill: test first, and the coverage, type-coverage and
  mutation gates stay at 100%. Every such fix must still run on 8.4 until
  phase 5.
- **From `vendor/`:** note the package. A later update fixes it. It is no
  reason to change our code.

### Rector in phase 5

When the constraint becomes `8.5.*`, Rector applies the PHP 8.5 set. On
2026-12-03, that set changed nothing under `app/`. If it does change
something by then:

- Review each change as a refactor, in its own commit, separate from the
  constraint.
- `check-lessons.php` fails when a changed line is quoted in a lesson. Lesson
  01 quotes `app/Blog/PostFilter.php`, for example. Then reread that lesson's
  prose as well as the snippet.

### Optional: 8.5 features that fit, after phase 5

None of these is needed for the upgrade. Each is its own light-track
refactor, after phase 5.

- **The `Uri\` extension in place of `parse_url()`.**
  `app/Markdown/MarkdownToHtmlConverter.php` is the only place that parses a
  URL: it takes the host from `app.url` to tell internal links from external
  ones. `Uri\Rfc3986\Uri::parse()` with `getHost()` follows the RFC, where
  `parse_url()` guesses. The gain is small, because `app.url` is our own
  setting. The three tests in
  `tests/Unit/Markdown/MarkdownToHtmlConverterTest.php` cover the behavior.
  Check the class's API in the PHP manual before you write it.
- **The pipe operator: no candidate.** `app/` has only two nested calls:
  `array_values(array_filter(...))` in `PostFilter` and `PageFilter`, and
  `trim(str_replace(...))` in `FrontMatterSerializer`. In both, the inner call
  takes more than one argument. Each step would need its own typed arrow
  function, which reads worse than the nested call.
- **`array_first()` and `array_last()`: no candidate.** `app/` has no
  `reset()`, `end()`, `array_key_first()` or `[0]` that they would replace.
- **`clone()` with new values: no candidate.** The value objects have no
  `with…()` methods, and nothing in `app/` clones.
- **`final` on promoted properties: nothing to gain.** The classes are
  already `final readonly`.
- **`#[\NoDiscard]`: not without a house rule.** It would fit almost every
  method of the final readonly classes, so using it is a choice of style,
  not something a single change decides.

A feature that should become house style, such as the pipe operator or
`#[\NoDiscard]`, goes into the `feature-development` skill first, so the next
agent writes it the same way. First try it on one class, to see that Pint,
PHPStan, Rector and Pest's mutation testing handle it.

## Phase 0 — Check Level27

On the host, over SSH and in the Level27 panel:

1. Can the site's web server run PHP 8.5? If not, stop here: the plan waits
   until Level27 offers it.
2. Which PHP does `php` in an SSH shell run (`php -v`), and does a separate
   `php8.5` exist (`ls /usr/bin/php*`)? On shared hosting, the CLI and the web
   server often choose their PHP separately. The deploy (`REMOTE_PHP`,
   `REMOTE_COMPOSER`) and the cron both use the CLI.
3. Which PHP does the cron line use (`crontab -l`)?
4. Save `php -m` for 8.4, so phase 4 can compare the extensions.

## Phase 1 — laravel-composer-audit allows 8.5

In the package's own repository, not here:

1. `"php": "8.4.*"` → `"php": "8.4.* || 8.5.*"`.
2. Run its tests, Larastan and Rector on 8.4 and on 8.5.
3. Tag a release; the package decides the number.

## Phase 2 — This project allows both (light track, Sail still on 8.4)

1. `composer.json`: `"php": "8.4.* || 8.5.*"`.
2. `composer update cedriekvos/laravel-composer-audit --with-dependencies`.
   This changes `composer.json`, so this time the content-hash changes too.
   `.ai/rules/composer-lock.md` still applies.
3. Rector's `withPhpSets()` follows the lowest PHP the constraint allows, so it
   keeps applying the 8.4 sets. Nothing in `rector.php` changes.
4. Run the full `composer qa` in the background, because `vendor/` changed.
5. Commit, for example `build(deps): allow PHP 8.5 next to 8.4`.
6. The user pushes and deploys. The server is still on 8.4.

Phase 4 needs this deploy first: every deploy after the switch must find a
lock that accepts 8.5.

## Phase 3 — Sail on 8.5

In the container:

1. `git mv docker/8.4 docker/8.5`, so the history follows the files.
2. In `docker/8.5/Dockerfile`, replace every `8.4` with `8.5`: the packages,
   `setcap /usr/bin/php8.5` and `/etc/php/8.5/cli/conf.d/99-sail.ini`. Keep the
   local changes. Moving to Sail's current Dockerfile is a separate change, so
   a broken build has one cause.
3. `compose.yaml`: context `./docker/8.5`, image `sail-8.5/app`.
4. `README.md`: `docker/8.5/`. The PHP version lines follow in phase 5.

On the host:

5. Edit `bin/deploy`: the `DEPLOY_IMAGE` default becomes `sail-8.5/app`, and the
   server check accepts both versions for now (`PHP_VERSION_ID >= 80400 &&
   PHP_VERSION_ID < 80600`).
6. Stop Sail with `sudo ./vendor/bin/sail down`, then build and start the new
   image: `sudo ./vendor/bin/sail build --no-cache`, then
   `sudo ./vendor/bin/sail up -d`. The PPA must have `php8.5-pcov`,
   `php8.5-xdebug`, `php8.5-swoole` and `php8.5-imap`. If one is missing, the
   build stops; then either drop the package from the list, or move to Sail's
   Dockerfile after all.

In a new Claude session:

7. Check `php -v` and that `php -m` lists pcov and xdebug.
8. Run `composer install`, then the full `composer qa` in the background.
9. Run the tests once with `./vendor/bin/pest --display-deprecations`. Fix the
   deprecations that come from our own code, as "What happens to the code"
   describes. For those from `vendor/`, note the package; a later update fixes
   them.
10. Browse the site and the admin with `LOG_DEPRECATIONS_CHANNEL=single` in
    `.env`, then read `storage/logs/laravel.log`. Remove the setting
    afterwards.
11. Commit, for example `build(docker): move the Sail image to PHP 8.5`.
12. The user pushes. A deploy is optional here: it builds in `sail-8.5/app`,
    and the server still runs 8.4, which the constraint allows.

## Phase 4 — Production on 8.5

On the host:

1. Switch the site to PHP 8.5 in the Level27 panel. If the CLI does not follow,
   set `REMOTE_PHP` and `REMOTE_COMPOSER` in `bin/deploy.env`, and change the
   cron line too. For example: `php8.5`, and `php8.5` followed by the path that
   `command -v composer` prints on the server. The deploy does not expand
   `$(…)` in these settings.
2. Compare `php -m` with the list from phase 0. pdo_sqlite and the extensions
   listed under "What was checked" must be there.
3. Run `./bin/deploy`. It runs `composer install` and rebuilds the config,
   route and view caches under 8.5.
4. Check:
   - the homepage, a post with code blocks, the microblog and the admin login;
   - `php artisan schedule:list`;
   - an hour later, `storage/logs/` on the server, after the first scheduled
     audit.

To go back, switch PHP to 8.4 in the panel (and in `bin/deploy.env` and the
cron, if you changed them). The code still allows 8.4.

## Phase 5 — Drop 8.4

Once production has run on 8.5 for a while without trouble:

1. `composer.json`: `"php": "8.5.*"`, then `composer update --lock`.
2. Rector now applies the 8.5 sets. Run `./vendor/bin/rector process
   --dry-run`. If it proposes changes, make them in a separate commit, as
   "Rector in phase 5" under "What happens to the code" describes.
3. `README.md`: "Built on PHP 8.5" and "PHP 8.5 with Composer".
4. `bin/deploy` (host): the server check accepts 8.5 only (`>= 80500 &&
   < 80600`).
5. Run the full `composer qa`, commit, and cut a release with the `release`
   skill. It covers phases 2, 3 and 5. No visitor sees a difference, so it is
   a patch release.
6. The user pushes and deploys.

`laravel-composer-audit` can keep allowing 8.4: it is a package, and other
apps may still run 8.4.

## Not part of this plan

- Moving `docker/` to Sail's current Dockerfile (packages.sury.org, the
  `PHP_EXTENSIONS` build argument, cpx).
- The optional 8.5 features under "What happens to the code".
- `bin/phpmd.phar` 2.15.0 is not part of `composer qa`. Check it on 8.5 when
  you next use it.
