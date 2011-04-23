Support for child themes was a popular request ([#18](https://github.com/retlehs/roots/issues/18)) and roots is now compatible with them.

Using a child theme would allow you to keep roots intact and up to date, while customizing it. There is a tradeoff however. One of the philosophies behind roots is to be clean and simple which is why we rewrite URLs in the form of `/wp-content/themes/roots/` to `/css`, `/js`, etc. Unfortunately, this doesn't work with child themes.

roots will automatically detect if the active theme is a child theme. If it is, the clean URL rewriting will be disabled and `get_stylesheet_directory_uri()` will work as usual.

By default, [header.php](https://github.com/retlehs/roots/blob/master/header.php) includes CSS and JS files from roots. To reference files from roots (the parent theme), use `get_template_directory_uri()`. For your child theme, use `get_stylesheet_directory_uri()`. Child themes work by overwriting the parent's CSS file. For more information, view WordPress' documentation on them: [[http://codex.wordpress.org/Child_Themes]]