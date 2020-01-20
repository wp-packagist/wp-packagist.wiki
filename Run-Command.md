> Open WordPress site in the browser.

#### Open WordPress HomePage

```
wp run
```

#### Automatic login as the WordPress admin user and open /wp-admin/ in the browser.

```
wp run admin
```

You can also log in as Custom user automatically:

```
wp run admin --user_id=5
```

> Login as a user with ID=5 in WordPress users table.

```
wp run admin --user_login=alain
```

> Login as a user with user_login=alain in WordPress users table.


```
wp run admin --user_email=email@site.com
```

> Login as a user with email=email@site.com in WordPress users table.

