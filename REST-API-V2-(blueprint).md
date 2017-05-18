# Repositories and composer packages

Short-term, the legacy phpList 3 should still handle the web interface, while the new code should cover the REST API and not call any of the phpList 3 code.

In general, Composer will be used to manage plugins and dependencies.

phpList 4 can be installed next to phpList 3, and both are intended to happily share the same DB.

# phplist/base-distribution

This package will be the basis of a new site. It will pull in the `phplist/phpList` package (the core) and by default also the `phplist/rest-api` package (the new REST API package) and (in the future) the `phplist/web-frontend` packages. Both dependencies are optional.

This package is intended to be cloned and then modified. It is not intended to be updated via Composer after the initial install (although updating the dependencies via `composer update` is fine).

# phplist/phpList

This is the phpList 4 core. It will have the following responsibilities:
* provide access to the DB via Doctrine models and repositories
* routing (which the web frontend and REST API will use)
* authentication (which the web frontend and REST API will use)
* logging
* a script for tasks to be called from the command line (or a cron job)
* tasks to create and update the DB schema

This package should not be modified locally. It should be updated via Composer.

# phplist/rest-api

This will be the new REST API. It will use functionality from `phplist/phpList`. It will not contain and SQL queries, but use functionality from the new core for DB access.

This package is optional, i.e. it will be possible to run phpList 4 without the REST API.

# phplist/web-frontend

This package can be created later. It will contain the web frontend for phpList 4 It will not contain and SQL queries, but use functionality from the new core for DB access.

This package is optional, i.e. it will be possible to run phpList 4 without a web frontend.

# Repository standards
All related repositories will
* be available as Composer packages on Packagist (including a badge)
* will have a Travis CI task  (including a badge)
* have the code checked with the PHP linter, PHPCS, PHPMD and unit tests (if applicable)

For the existing repository `phpList` (phpList 4), the CI checks will only cover the new code, not the existing code.
