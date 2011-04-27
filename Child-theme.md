Support for child themes was a popular request ([#18](https://github.com/retlehs/roots/issues/18)) and Roots is now compatible with them.

Using a child theme would allow you to keep Roots intact and up to date, while customizing it. There is a tradeoff however. One of the philosophies behind Roots is to be clean and simple which is why we rewrite URLs in the form of `/wp-content/themes/roots/` to `/css`, `/js`, etc. Unfortunately, this doesn't work with child themes.

Roots will automatically detect if the active theme is a child theme. If it is, the clean URL rewriting will be disabled and `get_stylesheet_directory_uri()` will work as usual.

By default, [header.php](https://github.com/retlehs/roots/blob/master/header.php) includes CSS and JS files from Roots. To reference files from roots (the parent theme), use `get_template_directory_uri()`. For your child theme, use `get_stylesheet_directory_uri()`. 

Usually, child themes work by overwriting the parent's CSS file (this is because `get_stylesheet_directory_uri()` points to the child theme's URI instead of the parent's). One of Roots' main benefits is the default stylesheet we include. To preserve this, it will always be included by default and will not be overwritten. There's a few solutions to this:

* Edit [functions.php](https://github.com/retlehs/roots/blob/master/functions.php) so that it isn't included
* Edit the actual Roots `style.css` file to remove/change whatever defaults you want
* Just redeclare CSS in the child's `style.css` and use the **cascading** feature of CSS

For more information, view WordPress' documentation on them: [[http://codex.wordpress.org/Child_Themes]]