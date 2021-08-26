## WordPress API

```console
wp pack help
```

You can type ID of request and press key.


| ID 	| desc    	|
|------------------	|---------	|
| 1           	| WordPress Versions Lists |
| 2 | WordPress Languages List |
| 3 | List Of TimeZone WordPress |
| 4 | Get plugin information by slug |
| 5 | Get theme information by slug |

### What is plugin/theme Slug? 

plugin/theme slug is the end part of the URL in WordPress Website.
e.g. for getting information ACF Plugin https://wordpress.org/plugins/advanced-custom-fields/
You must type only advanced-custom-fields.

More examples:

| plugin/theme URL 	| slug    	|
|------------------	|---------	|
| https://wordpress.org/plugins/wp-statistics/           	| wp-statistics |
| https://wordpress.org/plugins/classic-editor/ | classic-editor |
| https://wordpress.org/plugins/application-passwords/ | application-passwords |
| https://wordpress.org/themes/twentytwenty/ | twentytwenty |
| https://wordpress.org/themes/vw-corporate-business/ | vw-corporate-business |


![wp-packagist helper](https://raw.githubusercontent.com/wp-packagist/wp-packagist/master/docs/wp-pack-help.jpg)

## Documentation 

For show full document of WordPress package management using:

```console
wp pack docs
```

This command open documentation in the Web Browser. 

## Lunch editor

Launch system editor to edit `wordpress.json` file:

```console
wp pack edit
```

Edit wordpress.json file in a specific editor in macOS/Linux:

```console
EDITOR=vim wp pack edit
```

Edit wordpress.json file in a specific editor in windows platform:

```console
wp pack edit --editor=notepad++
```

List of editor in windows platform:
- notepad++
- atom
- vscode
 
```console
wp pack edit --editor=atom
```

## Remove WordPress Package File

For remove `wordpress.json` file:

```console
wp pack remove
```

If you want to remove without confirm:

```console
wp pack remove --force
```

## Show Package File

For Show information of current `wordpress.json` file:

```console
wp pack show
```

## Validation

For check validation of WordPress Package File:

```console
wp pack validate
```

This Command Check wordpress.json file syntax and Parameters values according to WordPress Package Management [Structure](https://github.com/wp-packagist/wp-packagist/wiki/WordPress.json-Parameters).

## Temporary File

After installing WordPress with Package Management or after executing any `update` command, a source file is created in the `~/.wp-cli/packagist/` folder and `wordpress.lock` in the current project directory. The basis for calculating the change in package parameters is to compare this file.

> WARNING: Don't remove `wordpress.lock` file in your project directory.
