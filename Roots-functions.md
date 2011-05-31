### functions.php
At the top we're including most of the functionality of the theme through separate files.

Everything defined in functions.php is to add theme support for post thumbnails, menus, and widgets.

We're also making sure that your `robots.txt` is optimized for SEO by following the [WordPress Codex](http://codex.wordpress.org/Search_Engine_Optimization_for_WordPress#Robots.txt_Optimization). It now looks like this:

```
User-agent: *
Disallow: /cgi-bin
Disallow: /wp-admin
Disallow: /wp-includes
Disallow: /wp-content/plugins
Disallow: /plugins
Disallow: /wp-content/cache
Disallow: /wp-content/themes
Disallow: /trackback
Disallow: /feed
Disallow: /comments
Disallow: /category/*/*
Disallow: */trackback
Disallow: */feed
Disallow: */comments
Disallow: /*?*
Disallow: /*?
Allow: /wp-content/uploads
Allow: /assets
```

### inc/roots-activation.php
See [[Theme Activation]]

### inc/roots-admin.php
* set CSS and JS to be included that's used throughout the WordPress admin
* add an admin notification if your site is using the default WordPress tagline (you'll want to always update that since it's used in the RSS feed)
* only keep up to 5 post revisions to avoid DB bloat
* allow more tags in TinyMCE including `<iframe>`

### inc/roots-options.php
Roots theme settings currently include the ability to:

* Select between Blueprint, 960.gs, and the other included grid frameworks
* Set the classes for your main content area and your sidebar
* Add your Google Analytics ID
* Show post author on all posts

### inc/roots-cleanup.php

#### Clean URLs for assets
* `/wp-content/themes/roots/css/` rewrites to `/css/`
* `/wp-content/themes/roots/js/` rewrites to `/js/`
* `/wp-content/themes/roots/img/` rewrites to `/img/`
* `/wp-content/plugins/` rewrites to `/plugins/`

#### Root relative URLs
Instead of seeing `http://sitename.com/` all over your source we've made mostly everything root relative

#### Cleaner search URLs
Thanks to [Mark Jaquith's Nice Search](http://txfx.net/wordpress-plugins/nice-search/) searches are now `/search/query/` instead of `/?s=query`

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

### inc/roots-htaccess.php

We're manually including [most of] the HTML5 Boilerplate `.htaccess` file. In the future this will be added to the theme settings.

If your `.htaccess` file isn't writable we throw an admin notice.

### inc/roots-hooks.php
Read about Hooks, Actions and Filters at the (http://codex.wordpress.org/Plugin_API#Hooks.2C_Actions_and_Filters)[WordPress Codex]

### inc/roots-actions.php
Read about Hooks, Actions and Filters at the (http://codex.wordpress.org/Plugin_API#Hooks.2C_Actions_and_Filters)[WordPress Codex]

### inc/roots-widgets.php
You can put your custom widgets in this file. Currently we've included just a vCard widget (which used to be hardcoded into `footer.php`)

### inc/roots-custom.php
Place your custom functions in this file