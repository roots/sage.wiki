If you're new to WordPress then you'll want to look at the [Template Hierarchy](http://codex.wordpress.org/Template_Hierarchy) entry from the Codex to understand how and when each of the files are being used.

### style.css
`style.css` is simply used to tell WordPress that we're a theme. The actual stylesheet you need to be editing is located at `css/app.css`

### header.php

### sidebar.php
All that's going on in here is adding support for widgets on the sidebar.

### footer.php
`footer.php` contains a widget area and simply shows the default copyright that shows the current year and sitename.

### functions.php
See [[Roots Functions]]

### front-page.php
During [[Theme Activation]] we create a page called Home and set it to be the static frontpage in the Reading Settings. `front-page.php` is the default template for the Home page. If you change your Reading Settings to show your latest posts instead of a static page, then you'll first want to delete `front-page.php` and then `index.php` will be used for your homepage.

### archive.php
`archive.php` is used for archives, categories, tags, etc. Refer to the WordPress [Template Hierarchy](http://codex.wordpress.org/Template_Hierarchy) to find out if you need to create other files based on `archive.php` to handle other areas. `archive.php` simply calls **The Loop** or `loop.php`.

### page.php templates
Roots comes with `page.php`, `page-custom.php`, and `page-full.php`. By default, only `page.php` is used until you assign another template to a page. You'll mainly want to edit `loop-page.php` to change the output.

* `page-custom.php` is identical to `page.php` but is there for you to quickly setup a custom template
* `page-full.php` excludes the sidebar

### single.php
`single.php` handles all posts. You'll mainly want to edit `loop-single.php` to change the output.

### loop.php
[The Loop](http://codex.wordpress.org/The_Loop) is used by WordPress to display posts.

* `loop.php` - used by `archive.php` and `index.php`
* `loop-page.php` used by `front-page.php` and all of the `page.php` templates
* `loop-search.php` used by `search.php`
* `loop-single.php` used by `single.php`


### search.php and searchform.php
The search results are called from `loop-search.php`

`searchform.php` is only slightly modified by the default WordPress search form to be a search input with a default placeholder.

### comments.php
The comments will output in HTML5 format within `<article>`'s rather than the WordPress default.

### 404.php
