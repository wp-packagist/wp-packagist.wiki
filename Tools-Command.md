> The cross-platform command for working on the files.

## Find Text and replace in a file

```console
wp pack tools find-replace <filepath> --find=<text> --replace=<text>
```

Change `PLUGIN_NAME_` to `MY_PLUGIN_` in the /wp-content/plugins/my-plugin/my-plugin.php file:

```
wp pack tools find-replace wp-content/plugins/my-plugin/my-plugin.php --find=PLUGIN_NAME_ --replace=MY_PLUGIN_
```

If You want to change Multiple text use `,` in the flags.

Change `PLUGIN_NAME_` to `MY_PLUGIN_` and `CMS` to `WordPress` in the `wp-content/plugins/my-plugin/my-plugin.php` file.

```
wp pack tools find-replace wp-content/plugins/my-plugin/my-plugin.php --find=PLUGIN_NAME_,CMS --replace=MY_PLUGIN_,WordPress
```

## Find Text and replace it in all files in dir and subfolders with custom extensions

```console
wp pack tools find-replace-files <dirpath> --find=<text> --replace=<text> --extension=<ext>
```

- default extensions is `php`.

Change `PLUGIN_NAME_` to `MY_PLUGIN_` in the all php files in the wp-content/plugins/my-plugin dir:

```
wp pack tools find-replace-files wp-content/plugins/my-plugin --find=PLUGIN_NAME_ --replace=MY_PLUGIN_
```

Change `NAME_` to `PLUGIN_` and `var` to `let` in the all js and php files in the wp-content/plugins/my-plugin dir:

```
wp pack tools find-replace-files wp-content/plugins/my-plugin --find=NAME_,var --replace=PLUGIN_,let --extension=php,js
```

## Rename File and Folders

Use [`wp eval`](https://developer.wordpress.org/cli/commands/eval/) command in the WP-CLI.

Rename `/wp-content/plugins/my-plugin/plugin-name.php` file to `/wp-conetnt/plugins/my-plugin/plugin.php`;

```console
wp eval '@rename(getcwd()."/wp-content/plugins/my-plugin/plugin-name.php", getcwd()."/wp-conetnt/plugins/my-plugin/plugin.php");'
```

## Find Text and replace it in all files name in dir and subfolders with custom extensions

```console
wp pack tools find-replace-files-name <dirpath> --find=<text> --replace=<text> --extension=<ext>
```

- default extensions is `php`.

Replace all `theme-name` to `my-theme` in the all `PHP files name` in the `wp-content/theme/my-theme`:

```console
wp pack tools find-replace-files-name wp-content/theme/my-theme --find=theme-name --replace=my-theme
```

You can also use multiple search-replace with a comma `,` in the top command.

## Remove A File

Use [`wp eval`](https://developer.wordpress.org/cli/commands/eval/) command in the WP-CLI.

Remove `/wp-content/my-plugin/composer.lock` file:

```console
wp eval '@unlink(getcwd()."/wp-content/my-plugin/composer.lock");'
```

## Make a Directory

```console
wp eval '@unlink(getcwd()."/wp-content/plugins/new-plugin");'
```

