# Configuration management updates report
The Forests website is based on the FarmOS distribution but it extends FarmOs with other custom configuration and configuration from contrib modules not included with FarmOS. Because of this we cannot manage drupal configuration with the usual configuration synchronisation tools. Instead we use the report provided by the [Configuration Update Manager](https://www.drupal.org/project/config_update) module at https://forests.stg.envs.utils.nfa.go.ug/admin/config/development/configuration/report.

![image](https://user-images.githubusercontent.com/1312689/210794894-17bb4011-1e98-4664-bc4d-9c260114b407.png)

Run the Full report to see the differences between the configuration items provided by the current versions of installed modules and the current configuration in the site database.

## Exporting configuration changes
When you have made changes to the configuration and are preparing a merge request you must ensure that your changes are exported to the correct custom module. We do not export to /config/sync like we would do in a normal Drupal project. The following steps should be carried out to ensure your changes will be imported automatically during a deployment.

When you add new or change existing configuration as part of a task, you must export the config to the Farm NFA custom module's config/install folder:
1. If the original config was provided by farm_nfa submodule, refresh the module's /config/install y running `drush config:devel-export`. For example, if you have updated `field.field.asset.forest.purpose`, which is provided by farm_nfa_forests, run `ddev drush config:devel-export farm_nfa_forests`.
2. If the original config was provided by FarmOS, drupal core or a contributed module, export the changes to the farm_nfa module as follows:
* Add the item to the `config_devel:` section of `farm_nfa.info.yml` if it it not already there.
* Run `ddev drush config:devel-export farm_nfa` to export the files to farm_nfa/config/install
3. Write one or more update hook to import the new configuration during deployment.
The hook will have the following format:
```
/**
 * A description of the configuration being imported.
 */
function farm_nfa_update_90XX(&$sandbox) {
  // Load the config items to be imported. Config yamls are placed in a folder
  // named after the update hook.
  $config_path = \Drupal::service('extension.path.resolver')->getPath('module', 'farm_nfa') . "/deployments/90XX";
  $process = Drush::drush(Drush::aliasManager()->getSelf(), 'config-import', ['--partial'], ['source' => $config_path]);
  $process->run();
}

```
**If you need to install a module and import configuration that depends on that module, the installation should be done in one update hook, and the dependent configuration should be imported in a subsequent update hook. This will avoid failures due to missing dependencies.**

4. Create a folder named for the current hook number. For example for `farm_nfa_update_9020` create the folder `farm_nfa/deployments/9020`
5. Copy the configuration file previously exported by `drush config:devel-export` into the deployments folder.
6. You should now test the deployment by reverting to a database snapshot from before you started working on the task. Run `ddev drush updb` to run the update hook and import the new configuration.

## Reviewing configuration changes

### Configuration updates report
The Configuration Update full report should be empty. You can access the report at [Configuration / Development / Synchronize / Updates report](https://forests.stg.envs.utils.nfa.go.ug/admin/config/development/configuration/report).

Click on the `Everything` button to see the full report. The first three sections of the report should be empty, and should look like this:

![image](https://github.com/National-Forestry-Authority/forests/assets/1312689/c4899bc0-0b32-4322-9efa-56c7f3ab5e6b)

**NOTE: The fourth section `Changed configuration items` should also be empty but currently it lists the FarmOs `views.view.plan_admin` configuration item. That is because the config yml file was not updated in FarmOs after the Drupal core update that introduced the change. We have not overridden the view in Forests, so we can ignore it.**

### Missing configuration items
If missing configuration items are listed in the first section of the report, this means that there are configuration files in the codebase (source config) that have not been imported into site config.

When you add a new configuration item it should appear in this list. If it does not, it means you have not exported it to a custom module. For example if you have added a new configuration item such as a view, and you have followed the steps listed [above](https://github.com/National-Forestry-Authority/forests/wiki/Configuration-management#exporting-configuration-changes), after step 5 you should see the new view listed here.

![image](https://github.com/National-Forestry-Authority/forests/assets/1312689/fbc57d9a-a400-41ff-bf3a-bb94a52ef085)

It would be possible to manually import the view configuration by clicking on the `Import from source` button.

**However we no not want to import manually on staging and production**__. 

We want to have the configuration automatically imported, which is what happens in step 6 [above](https://github.com/National-Forestry-Authority/forests/wiki/Configuration-management#exporting-configuration-changes) when the update hook is executed.

Sometimes there will be core or contrib configuration that we do not want to import. To clean up the report and make it easier to detect changes we can exclude these known missing config items from the report. We can administer these exclusions at [Configuration / Farm NFA / Farm NFA configuration update report](https://forests.stg.envs.utils.nfa.go.ug/admin/config/farm-nfa/settings).

**Missing and inactive items that we know about and do not want to see in the report can be added to the `Excluded configuration items` form.**

### Inactive optional items
If inactive optional items are listed in the second section of the report, this means that there are optional configuration files in the codebase (source config) that have not been imported into site config.

We don't expect to see anything in this list, unless a new module with optional configuration items is installed.

Sometimes there will be optional core or contrib configuration that we do not want to import. To clean up the report and make it easier to detect changes we can exclude these known optional config items from the report. We administer these exclusions at [Configuration / Farm NFA / Farm NFA configuration update report](https://forests.stg.envs.utils.nfa.go.ug/admin/config/farm-nfa/settings).

**Missing and inactive items that we know about and do not want to see in the report can be added to the `Excluded configuration items` form.**

### Added configuration items
If added configuration items are listed in the third section of the report, this means that there are new configuration in the site that have not be exported to source.

When you create a new configuration item during development, such as a new view, a new field in a content type, a new content type etc, you will see them in this section. This corresponds to step 1 [above](https://github.com/National-Forestry-Authority/forests/wiki/Configuration-management#exporting-configuration-changes). When you export the configuration in step 2 you should no longer see the config item in this section.

### Changed configuration items
If changed configuration items are listed in the fourth section of the report, this means that changes were made to existing site configuration, and those changes have not be exported.

Similar to the previous section, you will see config items in this section if you have changed an existing connfiguration. When you export the changes with `drush config:devel-export` you should no longer see them here.

## NFA overrides of configuration items
In some cases when we override core or farmOS configuration and export it to farm_nfa the configuration is not removed from the `Changed configuration items section`.

![image](https://github.com/National-Forestry-Authority/forests/assets/1312689/b76d672e-43f1-40bb-93cd-79ca3baf40b0)

This can happen when drupal determines that the original core or farmOS module's weight is lower than the farm_nfa module. The original source yml is found before the exported farm_nfa module and the report does not take our export into account. We can keep the updates report clean and legible by moving these known overrides to the `NFA overrides` section of the report. 

We can administer these overrides at [Configuration / Farm NFA / Farm NFA configuration update report](https://forests.stg.envs.utils.nfa.go.ug/admin/config/farm-nfa/settings)

Overridden items that we know about and do not want to see in the report can be added to the `overridden configuration items` form.

**NOTE: When you add overrides and exclusions these settings are also configuration that must be exported, this time to Farm NFA configuration update module. Use `ddev drush config:devel-export farm_nfa_config_update` to do that.**

### FarmOs version updates
When we upgrade to the latest version of farmOS there might have been changes made to core or farmOS modules that we would like to incorporate into our overrides. As part of the farmOS update process we should review the NFA overrides. If there are changes that we would like to import we have do do that manually.