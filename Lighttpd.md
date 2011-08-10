Add these rewrites in lighttpd.conf to properly use Roots on lighttpd:

```
url.rewrite-once = ( "^/css/(.*)$" => "/wp-content/themes/roots/css/$1",
                     "^/js/(.*)$" => "/wp-content/themes/roots/js/$1",
                     "^/img/(.*)$" => "/wp-content/themes/roots/img/$1",
                     "^/plugins/(.*)$" => "/wp-content/plugins/$1")
```