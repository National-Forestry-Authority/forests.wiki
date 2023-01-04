# Setting up a local development environment
## Set up the code base
```
git clone git@github.com:National-Forestry-Authority/forests.git
cd forests
ddev start
ddev composer install
```
## Configure Drupal settings
Add a sites/default/settings.local.php file with the following content:
```
<?php

// @codingStandardsIgnoreFile

use Drupal\Core\Installer\InstallerKernel;

assert_options(ASSERT_ACTIVE, TRUE);
\Drupal\Component\Assertion\Handle::register();

/**
 * Show all error messages, with backtrace information.
 *
 * In case the error level could not be fetched from the database, as for
 * example the database connection failed, we rely only on this value.
 */
$config['system.logging']['error_level'] = 'verbose';

/**
 * Disable CSS and JS aggregation.
 */
$config['system.performance']['css']['preprocess'] = FALSE;
$config['system.performance']['js']['preprocess'] = FALSE;

/**
 * Skip file system permissions hardening.
 *
 * The system module will periodically check the permissions of your site's
 * site directory to ensure that it is not writable by the website user. For
 * sites that are managed with a version control system, this can cause problems
 * when files in that directory such as settings.php are updated, because the
 * user pulling in the changes won't have permissions to modify files in the
 * directory.
 */
$settings['skip_permissions_hardening'] = TRUE;

/**
 * Hast salt.
 * You can generate the salt at
 * @link http://www.sethcardoza.com/tools/random-password-generator Hast salt. @endlink
 */
$settings['hash_salt'] = 'farm_nfa-test';

/**
 * Remove 'field_prefix' for new fields.
 */
$config['field_ui.settings']['field_prefix'] = '';

/**
 * Private file path
 */
$settings['file_private_path'] = DRUPAL_ROOT . '/private';

/**
 * Enable local development services and null cache bins.
 */
$settings['container_yamls'][] = DRUPAL_ROOT . '/sites/development.services.local.yml';

// https://www.drupal.org/node/2598914 -> 'Find cache bins'.
$cache_bins = [
  'bootstrap',
  'config',
  'corefix_static_no_serialize',
  'data',
  'default',
  'discovery',
  'dynamic_page_cache',
  'entity',
  'page',
  'render',
];

foreach ($cache_bins as $bin) {
  $settings['cache']['bins'][$bin] = 'cache.backend.null';
}

$settings['extension_discovery_scan_tests'] = TRUE;

$databases['default']['default'] = array(
  'database' => "db",
  'username' => "db",
  'password' => "db",
  'host' => 'ddev-forests-db',
  'driver' => "pgsql",
  'port' => 5432,
  'prefix' => "",
);

$config['farm_map_mapbox.settings']['api_key'] = 'pk.eyJ1IjoibWlyaWFtLWNhbWJyaWNvIiwiYSI6ImNrcW1kbGpycTAxZzIydXN0bWZkdmNwOHMifQ.x3x7xflLYfm3pzWaXK4V1w';

```
Add a sites/development.services.local.yml file with the following content:
```
# Local development services.
#
# To activate this feature, follow the instructions at the top of the
# 'example.settings.local.php' file, which sits next to this file.
parameters:
  twig.config:
    debug: true
    auto_reload: true
    cache: false
services:
  cache.backend.null:
    class: Drupal\Core\Cache\NullBackendFactory

```
## Import the database
Copy a recent database backup to .ddev/import-db/postgresql.db.sql. Then:
```
ddev ssh
psql -U db -c 'DROP SCHEMA public CASCADE; CREATE SCHEMA public; GRANT ALL ON SCHEMA public TO db; GRANT ALL ON SCHEMA public TO public;'
psql -U db db < /mnt/ddev_config/import-db/postgresql.db.sql
```
**@todo - make ddev pgsql_import work**
## Log in
```
ddev drush cr
ddev drush updb
ddev drush uli
```
# Development
## Import config
@todo

## Update FarmOS
@todo