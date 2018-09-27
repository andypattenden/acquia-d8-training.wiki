# Subtheming

Never alter code directly on a theme, create a subtheme instead.

## Inheritance
### Inherited from base:
* .theme
* .breakpoints.yml
* Templates (and base's base)
* .libraries.yml
* Images (as long as .libraries.yml is present in base theme)
* CSS (as long as .libraries.yml is present in base theme)
* JavaScript (as long as .libraries.yml is present in base theme)
* Screenshot

### Not inherited
* .info.yml
* logo.svg
* Regions
* Colour Module
* favicon.ico

## How to create
1. Create a new theme project
1. Declare name, description, type, core compatibility in .info.yml
1. Add base theme declaration: `base theme: classy`
1. Resources inherited from base theme so only enhancements are required