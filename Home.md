# Setting up a local development environment
## Install the codebase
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

$settings['hash_salt'] = 'mAqwULsZ53DcUF3ZhtOFbB5HbjrbXNbjmntZaqVp2lrEsCKms5ltzziMqxEEl4XDyD2mzJRbHA';

/**
 * Remove 'field_prefix' for new fields.
 */
$config['field_ui.settings']['field_prefix'] = '';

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
## Run pending update hooks and log in
```
ddev drush cr
ddev drush updb
ddev drush uli
```
# Development
## Updating FarmOS
The Forests website is based on the FarmOS Drupal distribution.
Update the version of FarmOS and the Drupal core and contrib module dependencies with:
```
ddev composer update farmos/farmos --with-dependencies
ddev drush cr
ddev drush updb
```
Sometimes you might see the following error about a core-composer-scaffold version mismatch, which can happen when farmOS upgrades core-composer-scaffold. 
```
Your requirements could not be resolved to an installable set of packages.

  Problem 1
    - Root composer.json requires drupal/core-composer-scaffold 9.5.7, found drupal/core-composer-scaffold[9.5.7] but the package is fixed to 9.5.5 (lock file version) by a partial update and that version does not match. Make sure you list it as an argument for the update command.
```
The problem can be resolved by updating core-composer-scaffold before updating farmOS i.e.
```
ddev composer update drupal/core-composer-scaffold
ddev composer update farmos/farmos --with-dependencies
ddev drush cr
ddev drush updb
```
### Contrib modules not provided by FarmOS
Additional contrib modules not provided by FarmOS can be updated individually, for example
```
ddev composer update drupal/modulename --with-dependencies
ddev drush cr
ddev drush updb
```
or for a major-version upgrade
```
composer require drupal/modulename:^2.0
ddev drush cr
ddev drush updb
```
Look in composer.json to see which contrib modules should be updated in this way.
## Configuration management
The Forests website is based on the FarmOS distribution but it extends FarmOs with other custom configuration and configuration from contrib modules not included with FarmOS. Because of this we cannot manage drupal configuration with the usual configuration synchronisation tools. Instead we use the report provided by the [Configuration Update Manager](https://www.drupal.org/project/config_update) module at http://forests.ddev.site/admin/config/development/configuration/report. 
![image](https://user-images.githubusercontent.com/1312689/210794894-17bb4011-1e98-4664-bc4d-9c260114b407.png)

Run the Full report to see the differences between the configuration items provided by the current versions of installed modules and the current configuration in the site database.

### Merging configuration changes
When you have made changes to the configuration and are preparing a merge request you must ensure that your changes are exported to the correct custom module. We do not export to /config/sync like we would do in a normal Drupal project. The following steps should be carried out to ensure your changes will be imported when they are deployed.

#### Configuration updates report
The Configuration Update full report should be empty. You can access the report at [Configuration / Development / Synchronize / Updates report](https://forests.stg.envs.utils.nfa.go.ug/admin/config/development/configuration/report).

Click on the `Everything` button to see the full report. The first three sections of the report should be empty, and should look like this:
![image](https://github.com/National-Forestry-Authority/forests/assets/1312689/c4899bc0-0b32-4322-9efa-56c7f3ab5e6b)

