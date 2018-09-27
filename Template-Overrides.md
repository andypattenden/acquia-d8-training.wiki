# Template Overrides

To override an existing template for a theme:
1. Locate existing template to be overridden
1. Copy it to theme's /templates/ directory

Can be general or specific e.g. overriding page.html.twig everywhere or only on a specific node

## Which template to override?
To help find which template to override, turn on Twig Debugging within **services.yml**

* [Debugging Twig templates](https://www.drupal.org/docs/8/theming/twig/debugging-twig-templates)
* [Debugging compiled Twig templates](https://www.drupal.org/docs/8/theming/twig/debugging-compiled-twig-templates)
* [Locating Template files with Debugging](https://www.drupal.org/docs/8/theming/twig/locating-template-files-with-debugging)

## Useful debugging statements
* `{{ dump() }}` - dumps everything
* `{{ dump(var) }}` - dumps the value of a var
* `{{ dump(base_path) }}` - dumps sites base path

[Twig Dump Docs](https://twig.symfony.com/doc/2.x/functions/dump.html)