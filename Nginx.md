Add these rewrites to properly use Roots on Nginx:

```
if (!-e $request_filename) {
	rewrite ^/css/(.*)$ /wp-content/themes/roots/css/$1 last;
	rewrite ^/js/(.*)$ /wp-content/themes/roots/js/$1 last;
	rewrite ^/img/(.*)$ /wp-content/themes/roots/img/$1 last;
	rewrite ^/plugins/(.*)$ /wp-content/plugins/$1 last;
	break;
}
```

(To troubleshoot rewrite rules, you can:  
Change error log level to debug: `error_log ... debug;`  
and specify `rewrite_log on;` inside the above if block.)
