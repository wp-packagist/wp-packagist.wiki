Install WordPress according to WordPress Package Management file `wordpress.json`.

```console
wp install
```

- WordPress Package management automatically creates your Database [DB_NAME] in the installing process.

## Rebuilding Database Tables

IF you want to Remove all MySQL tables before installing and create again automatically, use `--force` flag.

```console
wp install --force
```

## Disable remove WordPress security files

By default after installing WordPress with WordPress Package Management, for security removed `wp-config-sample.php`, `license.txt`, `readme.html` files and added Mu-Plugins for protecting of `wordpress.json` file.

If you want disables this action use --not-sec flag in command:

```console
wp install --not-sec
```

### Screenshot of Install command

![wp-packagist install](https://raw.githubusercontent.com/wp-packagist/wp-packagist/master/docs/wp-install.jpg)
