## Drupal Framework
Uses Symfony, composer, twig


## Page Call Process
Browser locates index.php for directions. Index.php acts as a Front Controller by taking Request object and producing a Response object
->
Router routes request to correct place and then the controller. Controller will build response, render array or JSON type data.
->
View creates the response, using Twig template, stores in Response object

### Drupal Directory Structure
#### core
Everything from Drupal core. Do not hack


## OOP

## MVC, Controllers and Routing
MVC = Model, View, Controller

Model = Business logic
View = Display Logic
Controller = Glue between model and view

The path Drupal is given by the http request is routed by Drupal's front controller within index.php to the php controller file (or a form) specified for the path a site visitor is requesting.

Once a request is routed, the coontroller returns a response - typically in an array.

### Controller vs Front Controller
Front Controller bootstraps Drupal into working state and handles incoming routing requests. This is index.php

Thin controllers are all other controllers

#### Whats in a controller file?
Contains code needed to create render array, or Symfony style request object, to send to Drupal so it can combine module's results with all other aspects of a page.

Controllers should be named in the format ModuleNameController.php and be in /src/Controller/ directory for the project as per the PSR-4 class autoloader standard.

## Services and the Services Controller
Resuable functionality globally available.

Resgisters with services container, e.g:
* access database
* send email
* Path aliasing
* Session manager
* String translation

Global functions and global variables in Drupal 7 have been replaced by Services in Drupal 8

## Hooks and PLugins in Drupal
Plugins are small pieces of functionality that are swappable, like PHP native interfaces but with extra
Implement difefrent behaviours via a common interface
* Images
* Blocks

Drupal 8 still depends on hooks

* [Hooks in Drupal 8](https://api.drupal.org/api/drupal/core%21core.api.php/group/hooks/8)
* [Plugins API](https://api.drupal.org/api/drupal/core%21core.api.php/group/plugin_api/8)
* [Plugins API Overview](https://www.drupal.org/docs/8/api/plugin-api/plugin-api-overview)


## Drupal Formatting and Coding Standards
Benefits:
* Open SOurce
* Community support
* Extensibility

[Drupal Coding Standards](https://www.drupal.org/docs/develop/standards)

### File Structure and Naming
* Each class must be in own file in /src/ directory
* File should be named after its class e.g. FooInterface -> FooInterface.php
* One class, interface or trait per file
* Don't use "Drupal" or "Class" in the name
* Interfaces should end in Interface.php
* Test class names should end in Test.php

### Classes and Namespaces
* Classes must use a namespace starting with \Drupal\module_name
  * Classes autolaod based on PSR-4 namespacing convention
  * The PSR-4 tree for modules startes under modulename/src
* When using a class in a different namespace, declare at top of file with **use**
* methods and properties of classes must specify visibility (public, protected, private)
  * The PHP style "var" declaration must not be used
* The use of public properties is discouraged as it can defeat purpose of OOP
* Protected or private properties and methods should not use an underscore prefix
* Makes sure to use type hinting when a function or method requires conformity to a specific interface
* Do not use a class as the type for type hinting. Specify an interface instead
* More details can be found in Drupal Coding standards

### PHP Indenting and Whitespace
* Indent with 2 spaces
* Lines shouild have no trailing whitespace
  * Lines should not be longer than 80 characters (in general)
  * user reasonable judgement, sometimes long function names, or various definitions or declarations will require more space
* Files should use Unix line endings, not Windows line endings
* Text files should end in a single newline
* Binary operators should have a space on either side, e.g.
  * `$foo + $bar` = Good
  * `$foo+$bar` = Bad
* Unary operators should not have a space bwtween the operator and the number or variable they affect, e.g.
  * `$this->temporaryNameIndex++;` = Good
  * `$this->temporaryNameIndex ++;` = Bad
* Put a space between the (type) and the $variable when casting a type, e.g.
  * `(int) $variable` = Good
  * `(int)$variable` = Bad
* Use `elseif` not `else if` when this type of control structure is needed
* When using a control structure (`if`, `for`, `while`, `elseif`, `switch`), have a space between the control keyword and the opening parenthesis
* Always use curly braces for control structures
  * Opening curly brace should be on same line as opening statement
  * Closing curly brace should be by itself and indented to same level as the opener


### Documentation within Code
Drupal uses a module that will detect and parse documentation text added in comment blocks that follows a specific syntax.

```php
/**
 * The summary comes first, on this line
 *
 * Next paragraph goes here.
 */
```

* Comments starting with `//` or with `/*` are not recognised as docblocks
* Each line starts with an `*` (aside from the opening line)
* A paragraph break is denoted by a line with only the beginning asterisk and nothing else
* The first line is considered the summary

[Documentation and comment standards](https://www.drupal.org/docs/develop/coding-standards/api-documentation-and-comment-standards)