# Composer home (for PHP 8.2 only)

This directory is mounted into the PHP 8.2 container as `/home/devilbox/.composer`
(Composer's home directory for the `devilbox` user).

Anything installed with `composer global require` (for example `laravel/installer`),
together with Composer's `config.json`, `auth.json` and download cache, is stored here,
so it survives container re-creation (`docker compose down` / `up`).

Global binaries are available in the PHP container via `~/.composer/vendor/bin`,
which is already part of `$PATH`.

Each PHP version has its own directory, because globally installed packages are
resolved against the PHP version they were installed with.

To reset all global packages for PHP 8.2, delete everything in this directory
except `README.md` and `.keepme`.
