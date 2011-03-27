If you're new to WordPress then you'll want to look at the [Template Hierarchy](http://codex.wordpress.org/Template_Hierarchy) entry from the Codex to understand how and when each of the files are being used.

### style.css
`style.css` is simply used to tell WordPress that we're a theme. The actual stylesheet you need to be editing is located at `css/style.css`

### css/style.css
The Roots `style.css` has a lot of [HTML5 Boilerplate's style](https://github.com/paulirish/html5-boilerplate/wiki/The-style) along with some helpful additions:

* all links and input buttons move down 1px by default when :active, see [One Pixel Shift Buttons](http://css-tricks.com/one-pixel-shift-buttons/)
* all headings come with a default slight text-shadow
* `.button` class that's an inline-block and can be applied to anything you want to look like a button. Comes with a default blue background + CSS3 gradients along with a slight box-shadow and text-shadow. It's also the same class used on post and comment navigation buttons.
* `#nav-main` has a default style similar to buttons and has built-in support for dropdown navigation if the parent items have any children
* `#nav-utility` is placed at the top right of the header by default
* built in support for [Gravity Forms](http://www.rootstheme.com/gravity-forms/)
* built in support for [jQuery Fancybox](http://fancybox.net/)

### header.php

### sidebar.php

### footer.php

### functions.php

### front-page.php
`front-page.php` is the default template for the Home page. If you change your site Reading Settings to show your latest posts instead of a static page, then `index.php` is the file that you'll want to edit for your homepage.

### archive.php
`archive.php` is used for archives, categories, tags, etc. Refer to the WordPress [Template Hierarchy](http://codex.wordpress.org/Template_Hierarchy) to find out if you need to create other files based on `archive.php` to handle other areas. `archive.php` simply calls **The Loop** or `loop.php`.

### page.php templates
Roots comes with `page.php`, `page-custom.php`, `page-full.php`, `page-sitemap.php`, and `page-subpages.php`. By default, only `page.php` is used until you assign another template to a page. You'll mainly want to edit `loop-page.php` to change the output.

* `page-custom.php` is identical to `page.php` but is there for you to quickly setup a custom template
* `page-full.php` excludes the sidebar
* `page-sitemap.php` lists all pages, posts, and archives for your site
* `page-subpages.php` will list any children pages

### single.php
`single.php` handles all posts. You'll mainly want to edit `loop-single.php` to change the output.

### loop.php

### search.php and searchform.php

### comments.php

### editor-style.css

### 404.php
[Default 404.php output example](http://www.rootstheme.com/img/docs/404.png)
