
##Why write a new theme? 

From #81: 

[According to the BuddyPress devs](https://buddypress.trac.wordpress.org/ticket/5759), the `bp-default` theme on which CBOX is based is now deprecated in favor of more native theme compatibility templates. I imagine that a 3.0 rewrite of cbox-mla would depart from cbox-theme and infinity, and instead use native BuddyPress templates. This would clean up the theme tremendously and allow for greater forward-compatibility with BuddyPress. Plus, it would give us the opportunity to think about using our own grid / framework (HTML5 Boilerplate? Bootstrap?) which could give us even more control over the layout and functionality. 

Ideally, this sort of project could be undertaken in cooperation with the CBOX folks, with the goal of creating a new, modern CBOX theme. 

***

A new CBOX theme could be written based on [underscores](http://underscores.me), which uses the Buddypress Theme Compat instead of the old templating system.  

## Principles and guidelines

* DRY
* Mobile-first
* Behavioral specs
* WP/BP unit-testing and CI

## Coding Standards

* [WordPress CSS standards](http://make.wordpress.org/core/handbook/coding-standards/css/)
* [SASS Guidelines](http://sass-guidelin.es) seem to provide enough opinion to prevent bikeshedding, but not so much as to be overwhelming

## Code Features

* [CSS3 Flexbox](http://learnlayout.com/flexbox.html)?

## Development Stack

### Dev Ops
* Grunt / Gulp
* LiveReload

### Starter Themes and CSS Frameworks
* [Bones](http://themble.com/bones/)
* Underscores + Foundation
  - [on integrating underscores and foundation](http://serverpress.com/news/building-a-blueprint-with-underscores-and-foundation/)
* [JointsWP, a blank starter theme with Foundation + SASS](http://jointswp.com/)
* [FoundationPress, Foundation's WordPress theme](http://foundationpress.olefredrik.com/)
* [GitHub Primer](http://primercss.io) (new, lightweight)
* [EMI](https://github.com/zoerooney/Emi) - ([generator](https://github.com/zoerooney/yo-emi))

### Package Management
* Bower?
* Composer?
