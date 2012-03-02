### functions.php
At the top we're including most of the functionality of the theme through separate files.

Everything defined in functions.php is to add theme support for post thumbnails, menus, and widgets.

### inc/roots-activation.php
See [[Theme Activation]]


### inc/roots-config.php
Unlike previous versions of Roots theme, as of v5 there is no theme options page within the Wordpress Admin area. Instead, several configuration settings have been added to the inc/roots-config.php file. These settings include:

* Set your default post excerpt length
* Enable or disable responsive styles
* Set default classes
* Enable and Set your Google Analytics ID

### inc/roots-cleanup.php

#### Root relative URLs
Instead of seeing `http://sitename.com/` all over your source we've made mostly everything root relative

#### Cleaner search URLs
Thanks to [Mark Jaquith's Nice Search](http://txfx.net/wordpress-plugins/nice-search/) searches are now `/search/query/` instead of `/?s=query`

[Read this answer](http://wordpress.stackexchange.com/a/19211) on WordPress Stack Exchange for information on how to use the clean search URLs with query variables.

#### Cleaner wp_head
* Feed links removed
* index/prev/next rel links removed
* Generator removed
* Shortlink removed
* Output of meta robots cleaned up
* Output of canonical rel cleaned up
* l10n.js deregistered
* jQuery manually loaded
* Gallery CSS and recent comments CSS removed

#### Cleaner [gallery]
* Now using `<figure>` and `<figcaption`>
* Links to file by default instead of attachment page

#### Remove dashboard widgets
* Incoming links
* Plugins
* WordPress Blog
* WordPress News

We also:

* add an admin notification if your site is using the default WordPress tagline (you'll want to always update that since it's used in the RSS feed)
* only keep up to 5 post revisions to avoid DB bloat
* allow more tags in TinyMCE including `<iframe>`

### inc/roots-htaccess.php

If your `.htaccess` file isn't writable we throw an admin notice. We also include [most of] the HTML5 Boilerplate `.htaccess` file.

#### Clean URLs for assets
* `/wp-content/themes/roots/css/` rewrites to `/css/`
* `/wp-content/themes/roots/js/` rewrites to `/js/`
* `/wp-content/themes/roots/img/` rewrites to `/img/`
* `/wp-content/plugins/` rewrites to `/plugins/`


### inc/roots-hooks.php
Read about Hooks, Actions and Filters at the [WordPress Codex](http://codex.wordpress.org/Plugin_API#Hooks.2C_Actions_and_Filters)

### inc/roots-actions.php
Read about Hooks, Actions and Filters at the [WordPress Codex](http://codex.wordpress.org/Plugin_API#Hooks.2C_Actions_and_Filters)

### inc/roots-widgets.php
You can put your custom widgets in this file. Currently we've included just a vCard widget (which used to be hardcoded into `footer.php`)

### inc/roots-custom.php
Place your custom functions in this file