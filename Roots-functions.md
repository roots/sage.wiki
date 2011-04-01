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

### includes/roots-activation.php
See [[Theme Activation]]

### includes/roots-admin.php
* set CSS and JS to be included that's used throughout the WordPress admin
* add an admin notification if your site is using the default WordPress tagline (you'll want to always update that since it's used in the RSS feed)
* only keep up to 5 post revisions to avoid DB bloat
* allow more tags in TinyMCE including `<iframe>`

### includes/roots-options.php
Roots theme settings [(see screenshot)](http://www.rootstheme.com/img/roots-settings.png) currently include the ability to:

* Select between Blueprint or 960gs (12, 16 or 24 columns)
* Set the classes for your main content area and your sidebar
* Add your Google Analytics ID
* Show post author on all posts
* Add official Twitter button to posts
* Add official Facebook and Twitter buttons to footer
* Show vCard in footer

### includes/roots-ob.php
Thanks to a function created by [Dagon Design](http://www.dagondesign.com/articles/wordpress-hook-for-entire-page-using-output-buffering/) we can hook into the entire HTML output.

Currently we're only using this to stop the All in One SEO plugin from adding comments into wp_head.

### includes/roots-cleanup.php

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

### includes/roots-htaccess.php

We're manually including [most of] the HTML5 Boilerplate `.htaccess` file. In the future this will be added to the theme settings.

If your `.htaccess` file isn't writable we throw an admin notice.