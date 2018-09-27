# Templates

[Uses Twig](https://twig.symfony.com/)
Files end in .html.twig.
Supply markup to render what is seen in browsers
Contains mix of HTML and Twig syntax.

Discourgaed to create markup in module PHP files.
Most module markup can be found in [.html.twig templates](https://www.drupal.org/node/2640110)

## Template Heirachy
Templates render from most specific to least specific:

* field.html.twig
  * node.html.twig
    * region.html.twig
      * page.html.twig
        * html.html.twig

## Default templates
* html.html.twig - declares head and body and doc type
* page.html.twig - implements regions adding divs/classes
* region.html.twig - used when rendering regions
* block.html.twig - used to markup blocks. Nested within regions
* node.html.twig - Used when nodes are called
* taxonomy.html.twig
* field.html.twig - markup for fields. Nested within nodes
* comment.html.twig - markup for comments. Nested within nodes
* comment-wrapper.html.twig
* forums.html.twig
* maintenance-page.html.twig
* search-result.html.twig

## Docs
* https://www.drupal.org/node/2513632
* https://twig.symfony.com/doc/2.x/templates.html
