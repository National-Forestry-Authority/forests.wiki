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

