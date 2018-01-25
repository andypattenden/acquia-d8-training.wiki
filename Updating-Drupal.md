# Updating Drupal

View available updates by navigating to **Reports** > **Available Updates**

Updating Drupal requires FTP or SSH access and is a manual process.

Read the [UPGRADE.txt](https://api.drupal.org/api/drupal/core%21UPGRADE.txt/8.0.x). This details the upgrade steps.

Summary of steps:
* Backup
* Put site into Maintenance mode - **Administration** > **Configuration** > **Development** > **Maintenance mode**
* Remove `core` and `vendor` directories and top-level files excluding those manually added.
* If modified `settings.php`, take a backup and copy `default.settings.php` to `settings.php` to overwrite.
* Download Drupal release archive
* Extract to folders
* Reapply any modifications including `settings.php`
* Run `update.php`
* Verify update by checking **Administration** > **Reports** > **Status report**
* Disable Maintenance mode