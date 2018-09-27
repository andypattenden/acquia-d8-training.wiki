# Creating Themes

[Drupal 8 Theming](https://www.drupal.org/docs/8/theming/)

## Naming
Project names are important as the project name is the "key" so must be **unique**.

Name of the theme **must** match the directory name that the theme is in.

Conventions:
* All lowercase beginning with a letter
* No spaces, dashes or punctuation
* Can contain underscores and numbers (not leading)

## .info.yml

This file is the only required file of a theme.

Declares:
* theme name label
* type of project (module or theme)
* core compatibility
* regions and feature overrides
* location of CSS and other required files

Optional values not specified will use Drupal's default

### libraries-extend
Use an existing library in Drupal

```
libraries-extend:
  core/drupal.user:
    - mytheme/user1
    - mytheme/user2
```

### libraries-override
Override an existing library

```
libraries-override:
  core/drupal.collapse: mytheme/collapse
```

### stylesheet-remove (deprecated, use libraries-override)
Remove a stylesheet from being loaded.
```
stylesheets-remove:
  - core/assets/vendor/normalize-css/normalize.css
```

More info available at [Drupal 8 Theming Guide](https://www.drupal.org/docs/8/theming-drupal-8/defining-a-theme-with-an-infoyml-file#stylesheets_remove)

### 

## .settings.yml
Drupal automatically looks for logo.svg within the theme's directory. To use a different format, a setting definition must be added to the .setting.yml file

## .libraries.yml
Used for common assets

### Remote assets
Define container in .libraries.yml
Syntax can be found on [Drupal 8 Theming Guide](https://www.drupal.org/docs/8/theming-drupal-8/adding-stylesheets-css-and-javascript-js-to-a-drupal-8-theme)

### Dependencies
Define in .libraries.yml

e.g.

```
global-js:
  dependencies:
    - core/jquery
```
Syntax can be found on [Drupal 8 Theming Guide](https://www.drupal.org/docs/8/theming-drupal-8/adding-stylesheets-css-and-javascript-js-to-a-drupal-8-theme)


## Breakpoints
Added to .breakpoints.yml file

Breakpoint name syntax of projectname.descriptor e.g. bartik.narrow

[Drupal 8 Working with Breakpoints](https://www.drupal.org/docs/8/theming-drupal-8/working-with-breakpoints-in-drupal-8)