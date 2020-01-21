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

### Screenshot of Install command

![wp-packagist install](https://raw.githubusercontent.com/wp-packagist/wp-packagist/master/screenshot/wp-install.jpg)
