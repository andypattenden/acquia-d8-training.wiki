# Introduction to Themes

Themes control how a Drupal site will look.

A Drupal theme overrides anything from Drupal Core - html, css, javascript etc

Chain of command: PHP > HTML > CSS + JavaScript

Template engine is Twig - cant use PHP in templates

Three types:
1. Contributed - available at [Drupal Download &amp; Extend](https://www.drupal.org/project/project_theme)
1. Commercial - paid for
1. Custom

Contributed can be:
1. Contributed configurable
1. Base - designed to be extended by sub-themes
1. Starter - give a blank screen and framework to add own CSS

Block regions are determined by a theme.

## View Installed Themes
1. Navigate to **Appearance**
1. The themes installed are listed

## Themers
Have:
* in depth Drupal knowledge
* CSS/HTML JavaScript experience
* PHP basics

## Anatomy of a Theme
Made up of many files, most commonly:
* .info.yml file
* libraries.yml file
* Imagess, CSS, JS
* Twig (html.twig) template files
* .theme file
* screenshot.png
* logo.svg

### .theme
Used to store theme-specific PHP functions, preprocess functions and hooks