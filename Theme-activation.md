## Installing
Download Roots and upload it to `/wp-content/themes/roots/` - then you can activate the theme through the WordPress admin

## Activation

Since there still isn't a WordPress theme activation hook we're using [Lloyd Budd's method](http://foolswisdom.com/wp-activate-theme-actio/) to do a few things once you activate Roots. Currently everything will happen every time to activate the theme - in future releases all of these will become options.

### Automatically create Home page
When you activate Roots we'll automatically create a page called **Home** with filler content. We then automatically set the Reading Settings of the blog to make the Home page the static frontpage. 

If your site isn't going to have a static homepage and instead will be showing your latest posts, you'll need to go into the Reading Settings after theme activation and change this.

### Automatically set the permalink structure
Roots will automatically set the permalink structure to `/%year%/%postname%/`. In previous versions we used `/%category%/%postname%/` but changed due to performance reasons. More information can be found on the WordPress Codex under [Using Permalinks](http://codex.wordpress.org/Using_Permalinks#Structure_Tags).

This can be changed at anytime from the Permalinks page, but anytime you re-activate the theme it'll set it back to `/%year%/%postname%/`.

### Change the uploads folder and options
Instead of the default `/wp-content/uploads/` we tell WordPress to use simply `/assets/` and to _not_ organize uploads by year and month.

### Automatically create the menus and set their locations
Roots comes with two navigations by default: Primary and Utility. We create the menus, automatically set their locations, and then add all current pages to the Primary Navigation.