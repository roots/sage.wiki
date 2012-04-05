**Note: You must activate Roots itself before using a child theme. See [#162](https://github.com/retlehs/roots/issues/18).**

Support for child themes was a popular request ([#18](https://github.com/retlehs/roots/issues/18)) and Roots is now compatible with them.

Using a child theme would allow you to keep Roots intact and up to date, while customizing it. There is a tradeoff however. One of the philosophies behind Roots is to be clean and simple which is why we rewrite URLs in the form of `/wp-content/themes/roots/` to `/css`, `/js`, etc. Unfortunately, this doesn't work with child themes.

Roots will automatically detect if the active theme is a child theme. If it is, the clean URL rewriting will be disabled and `get_stylesheet_directory_uri()` and `get_stylesheet_uri()` will work as usual.

Default WordPress behaviour is only the child theme's style.css is loaded. They suggest you use @import to load the parent's style.css if needed. However, @import is bad for performance and shouldn't be used.

Default roots behaviour is to include the following CSS in this order:

`themes/roots/style.css`

`themes/<child>/style.css`

To modify this, look in `themes/roots/inc/roots-action.php` for the `roots_get_stylesheets` function. You can easily modify what CSS you want loaded and in what order for child themes.

To reference files from roots (the parent theme), use `get_template_directory_uri()`. For your child theme, use `get_stylesheet_directory_uri()`.

For more information, view WordPress' documentation on them: [[http://codex.wordpress.org/Child_Themes]]

## Filters & Actions

If you want to override default Roots functionality for a filter or action, it may be necessary to add a priority (see [#211](https://github.com/retlehs/roots/issues/211)). The 3rd argument to add_filter/add_action is the priority (default is 10).

```php
<?php add_action( $tag, $function_to_add, $priority, $accepted_args ); ?>
<?php add_filter( $tag, $function_to_add, $priority, $accepted_args ); ?>
```

Priority:

> Used to specify the order in which the functions associated with a particular action are executed. Lower numbers correspond with earlier execution, and functions with the same priority are executed in the order in which they were added to the action.

Reference: http://codex.wordpress.org/Function_Reference/add_filter