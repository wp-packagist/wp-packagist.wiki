> The cross-platform command for working on the files.

## Find Text and replace in a file

```console
wp pack tools find-replace <filepath> --find=<text> --replace=<text>
```

Change `PLUGIN_NAME_` to `MY_PLUGIN_` in the /wp-content/my-plugin/my-plugin.php file:

```
wp pack tools find-replace wp-content/my-plugin/my-plugin.php --find=PLUGIN_NAME_ --replace=MY_PLUGIN_
```

If You want to change Multiple text use `,` in the flags.for example:

Change `PLUGIN_NAME_` to `MY_PLUGIN_` and `CMS` to `WordPress` in the `wp-content/my-plugin/my-plugin.php` file.

```
wp pack tools find-replace wp-content/my-plugin/my-plugin.php --find=PLUGIN_NAME_,CMS --replace=MY_PLUGIN_,WordPress
```

## Find Text and replace it in all files in dir and subfolders with custom extensions

```console
wp pack tools find-replace-files <dirpath> --find=<text> --replace=<text> --extension=<ext>
```

- default extensions is `php`.

Change `PLUGIN_NAME_` to `MY_PLUGIN_` in the all php files in the wp-content/my-plugin dir:

```
wp pack tools find-replace-files wp-content/my-plugin --find=PLUGIN_NAME_ --replace=MY_PLUGIN_
```

Change `NAME_` to `PLUGIN_` and `{var}` to `{let}` in the all js files in the wp-content/my-plugin dir:

```
wp pack tools find-replace-files wp-content/my-plugin --find=NAME_,{var} --replace=PLUGIN_,{let} --extension=js
```
