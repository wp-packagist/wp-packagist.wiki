> Open WordPress site in the browser.

#### Open WordPress HomePage

```console
wp run
```

> This command only run your WordPress site URL in the browser, if you want to serve with PHP use `wp server` command.


#### Automatic login as the WordPress admin user and open /wp-admin/ in the browser.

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

