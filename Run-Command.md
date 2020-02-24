> Open WordPress site in the browser.

### Open WordPress Home Page

```console
wp run
```

> This command only run your WordPress site URL in the browser, if you want to serve with PHP use `wp server` command.


### Automatic login as the WordPress admin user and open /wp-admin

```console
wp run admin
```

You can also log in as Custom user automatically:

```console
wp run admin --user_id=5
```

> Login as a user with ID=5 in WordPress users table.

```console
wp run admin --user_login=alain
```

> Login as a user with user_login=alain in WordPress users table.


```console
wp run admin --user_email=email@site.com
```

> Login as a user with email=email@site.com in WordPress users table.

 - Thanks to <a href="https://github.com/aaemnnosttv" target="_blank">@aaemnnosttv</a> for `wp-cli-login-command` package.

### Open Custom URL of WordPress in browser

```console
wp run <slug>
```

For example, show `http://site.com/contact` in the browser

```console
wp run contact
```

show list of users orders pages in Woocommerce:

```console
wp run /my-account/orders/
```

> IN the Windows platform, if you add one slash in the first character slug `wp run /contact` and browser showed your current path instead of WordPress URL wrongly. You must add double slash `wp run //contact` or not add any slash `wp run contact` in the first character of your slug command.
