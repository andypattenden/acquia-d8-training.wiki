URL aliases are used to make URL paths friendly. By default they are in the format of `/content_type/node_id` e.g. `/node/3`. Patterns can be used to map content type paths to aliases
e.g. an article content type node `/node/2` could be aliased to `/article/my-article`

To setup Patterns, [install the modules](https://github.com/andypattenden/acquia-d8-training/wiki/Installing-Modules):
* [Pathauto](https://www.drupal.org/project/pathauto)
* [Token](https://www.drupal.org/project/token)
* [CTools](https://www.drupal.org/project/ctools)

Navigate to **Configuration** > **URL aliases**

This lists all the current aliases for nodes.

Click **Patterns** to view the Patterns currently setup

## Add a Pattern
1. Click **+ Add Pathauto pattern**
1. Select the Pattern type e.g. Content
1. Enter a **Path pattern** using the desired tokens e.g. `content/[node:title]`
1. Choose the **Content type**s to apply to
1. Set the **Label**
1. Click **Save**

## Delete Aliases
*** Note: never run this on production ***
1. Navigate to **Delete aliases** on the Patterns screen
1. Select which aliases are to be deleted
1. Click **Delete aliases now!**

## Generate Aliases
*** Note: this only needs to be performed if aliases don't exist for existing content, new content will automatically have aliases created if Pathauto has been installed and configured for the content type ***
1. Navigate to **Bulk generate** on the Patterns screen
1. Select which aliases are to be generated
1. Click **Update**
1. Aliases will now be listed on the **List** tab