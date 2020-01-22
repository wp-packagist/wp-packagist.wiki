### Disable Direct Access

For the security of WordPress Package Management file (`wordpress.json`), We can disable direct Access to Show this file with URL e.g. (`site.com/wordpress.json`).

WordPress Package Management create a `mu-plugin` that add a new filter to `mod_rewrite_rules` in WordPress.

``` apacheconf
# Protect wordpress.json
<Files ~ "^(wordpress.json|wp-cli.yml|wp-cli.local.yml)">
    Order Allow,Deny
    Deny from all
</Files>
```

IF you don't see the above codes in your `.htaccess` file. You must flush rewrite WordPress Permalink again.

```console
wp rewrite flush
```

Also, you can go to the WordPress admin URL in the browser, in Permalink settings Page `(wp-admin/options-permalink.php)` and click to `Save Changes` button.
