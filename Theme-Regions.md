# Theme Regions

Areas blocks are assigned to
Drupal has default regions that will be used if no custom regions are declared in .info.yml
If you decalre one custom region, you must declare all others otherwise Drupal will only use the one declared region.
Three files to customise regions:
* .info.yml
* Render page.html.twig template
* Style with CSS

Default regions can be found on [Drupal.org](https://www.drupal.org/docs/8/theming-drupal-8/adding-regions-to-a-theme)

Two hidden regions which must be decalred if any custom ones have been declared:
* page_top
* page_bottom

Not used for blocks but modules and Drupal System messages use them

Order of declared regions and the labels in .info.yml is the order they will be displayed on **Block Layout** screen