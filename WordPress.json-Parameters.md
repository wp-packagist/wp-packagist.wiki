## Structure

WordPress Package management file has a `JSON Structure` that includes the following sections:

| name     	| Description                                                                                                                   	|
|----------	|-------------------------------------------------------------------------------------------------------------------------------	|
| [Core](https://github.com/wp-packagist/wp-packagist/wiki/WordPress.json-Parameters#core)     	| WordPress Core Config, include WordPress version, language, MultiSite or non-Multisite, list of all blogs WordPress (Required) 	|
| [Config](https://github.com/wp-packagist/wp-packagist/wiki/WordPress.json-Parameters#config)   	|  WordPress Site Options, include WordPress site URL and title, Information of admin account, List of WordPress User, Constant in the wp-config.php file, WordPress options table, WordPress Cookie prefix, WordPress REST-API, WordPress timezone, Active WordPress theme name, WordPress Permalink structure (Required)                                                                                                                           	|
| [Dir](https://github.com/wp-packagist/wp-packagist/wiki/WordPress.json-Parameters#dir)      	|   Change wp-content, themes, plugins, uploads WordPress directory name or path.                                                                                                                             	|
| [MySQL](https://github.com/wp-packagist/wp-packagist/wiki/WordPress.json-Parameters#mysql)    	|    Configure WordPress Database Settings (Required)                                                                                                                       	|
| [Plugins](https://github.com/wp-packagist/wp-packagist/wiki/WordPress.json-Parameters#plugins)  	|   WordPress Plugins List                                                                                                                            	|
| [Themes](https://github.com/wp-packagist/wp-packagist/wiki/WordPress.json-Parameters#themes)   	|   WordPress Themes List                                                                                                                            	|
| [Commands](https://github.com/wp-packagist/wp-packagist/wiki/WordPress.json-Parameters#commands) 	|  Run your `wp-cli` command or global command in the platform when WordPress is installed completely.                                                                                                                             	|


## Core

```yaml
"core": {
    "version": "latest",
    "locale": "en_US",
    "network": false,
  }
```

| name 	| Require 	| Default value 	|
|------	|----------	|---------------	|
|   version   	|       Yes   	|           latest    	|
|    locale  	|         - 	|         en_Us      	|
|    network  	|         - 	|            false   	|


### version

> The set version of WordPress.

#### Last Version
If you want to install the last version of WordPress, use `master` or `latest` or `last` or `*` value for the version parameter.

```yaml
"version": "master" 
```

#### Nightly Version
If you want to install the nightly version of WordPress, use `nightly` value for the version parameter.

```yaml
"version": "nightly" 
```

#### Custom Version
If you want to install the custom version of WordPress, use the version of WordPress value for the version parameter.

```yaml
"version": "5.1.4" 
```

##### How to get the list of WordPress Version?

use `wp pack help` command. [read more](https://github.com/wp-packagist/wp-packagist/wiki/Helper)

### locale

> The set of WordPress Locale.

Add WordPress Locale code in the parameter.

```yaml
"locale": "en_US"
```

For example, change WordPress language to Persian

```yaml
"locale": "fa_IR"
```

##### How to get the list of WordPress Locale?

use `wp pack help` command. [read more](https://github.com/wp-packagist/wp-packagist/wiki/Helper)


### network

> Determine that you want to install/update WordPress single site or Multisite.

#### WordPress single Site

If you want to install/update a WordPress single site, only set `false` in the parameter.

```yaml
"network": false,
```

#### WordPress MultiSite

WordPress Multisite use this structure for the `network` parameter.

```yaml
"network": {
  "subdomain": true,
  "sites": [
    {
     "slug": "arabic",
     "title": "My Arabic site title",
     "email": "email@site.com",
     "public": true
    }
   ]
}
```

##### SubDomain

The subdomain is a `boolean value`.
if you want to create a multisite in WordPress with subdomain URL e.g. `slug.domain.com` set true. otherwise use `false` value if you want to create a URL with slash e.g. `domain.com/slug`;

##### Sites

sites parameter is a `Multidimensional Arrays` that contain the list of blogs in WordPress multisite.

| name   	| Description                                                                   	|
|--------	|-------------------------------------------------------------------------------	|
| slug   	| The slug of URL this blog                                                     	|
| public 	| set true if you want to create a `public` blog or set false for creating `private` blog 	|
| title  	| The blog title                                                                	|
| email  	| the blog admin email                                                          	|


For example, we want to create two blogs in WordPress multisite without subdomain URL structure:

```yaml
"network": {
 "subdomain": false,
 "sites": [
  {
   "slug": "video",
   "title": "My Video site title",
   "email": "video@site.com",
   "public": true
  },
  {
   "slug": "book",
   "title": "My Book site title",
   "email": "book@site.com",
   "public": false
  }
 ]
}
```

- The list Of blog slug that reserved by WordPress core and cannot be used: `page`, `comments`, `blog`, `files`, `feed`.

## Config

```yaml
"config": {
    "url": "http://site.com",
    "title": "My Site Title",
    "theme": "twentyseventeen",
    "timezone": "Asia/Tehran",
    "rest-api": {
      "prefix": "wp-json",
      "disable": [
        "wp/v2/users"
      ],
      "link": false,
      "cros": "*",
      "header": ["Link", "X-Content-Type-Options"]
    },
    "cookie": "wpcookie_",
    "xml-rpc": false,
    "constant": {
      "WP_DEGUB": "true",
      "CUSTOM_USER_TABLE": "$table_prefix.'my_users'"
    },
    "options": {
      "blogdescription": "WordPress site description",
      "[table-prefix]name": "value",
      "option_name": {
        "value": "option_value",
        "autoload": "yes"
      },
      "my-plugin-option": {
        "opt_key_1": "value",
        "opt_key_2": [
          "item_1",
          "item_2"
        ]
      }
    },
    "permalink": {
      "common": "/%year%/%postname%/",
      "category": "category",
      "tag": "/tag/"
    },
    "admin": {
      "admin_user": "admin",
      "admin_pass": "user_password",
      "admin_email": "alain@site.com",
      "first_name": "Alain",
      "last_name": "Schlesser",
      "display_name": "Alain Schlesser",
      "meta": {
        "show_admin_bar_front": "false"
      }
    },
    "users": [
      {
        "user_login": "daniel",
        "user_pass": "user_password",
        "user_email": "daniel@site.com",
        "role": "subscriber",
        "first_name": "Daniel",
        "last_name": "Bachhuber",
        "display_name": "Daniel Bachhuber",
        "meta": {
          "show_welcome_panel": 0,
          "show_admin_bar_front": "false"
        }
      }
    ],
    "emoji": true
}
```

### URL

WordPress Site URL with the protocol e.g. `https://site.com` or `http://localhost/wp`.

```yaml
"url": "http://site.com"
```

### Title

WordPress Site title.

```yaml
"title": "my site title"
```

### Theme

Set the active theme in WordPress. value is the theme's directory name.

```yaml
"theme": "twentynineteen"
```

> IF You want to active a custom theme in the installing process, First add in Themes parameter, then put the theme directory name in config.

### Timezone

Set the WordPress timezone.

```yaml
"timezone": "America/New_York"
```

##### How to get the list of WordPress timezone?

use `wp pack help` command. [read more](https://github.com/wp-packagist/wp-packagist/wiki/Helper)

### REST API

> WordPress REST API Configuration.

#### Perfix

If you want to change the WordPress REST API prefix URL, use the `prefix` parameter. for example, we change the WordPress REST API URL from `http://site.com/wp-json/` to `http://site.com/api/`.

```yaml
"rest-api": {
      "prefix": "api"
 }
```

#### Disable Route

If you want to disable all endpoints for the `anonymous user` in WordPress REST API:

```yaml
"rest-api": {
      "prefix": "wp-json",
      "disable": "all"
  }
```

If you want to disable the custom list endpoint for the anonymous user in WordPress REST API:

```yaml
"rest-api": {
      "prefix": "wp-json",
      "disable": [
        "wp/v2/users",
        "wp/v2/media"
      ]
  }
```

#### Links

IF you want to remove WordPress REST API links from `<head>` tag in your template, only set `false` for the `link` value.

```yaml
"rest-api": {
      "prefix": "wp-json",
      "link": false
  }
```

#### Cross

IF you want to allow access cross-origin for WordPress REST API, use the `cross` parameter.

```yaml
"rest-api": {
      "prefix": "wp-json",
      "cross": "*"
  }
```

For multiple domain use array value:

```yaml
"rest-api": {
      "prefix": "wp-json",
      "cross": ["http://site.com", "https://google.com"]
  }
```

#### Header

IF you want to remove custom header requests from WordPress REST API, use the `header` parameter.

```yaml
"rest-api": {
      "prefix": "wp-json",
      "header": ["Links"]
  }
```

#### Complete Disable REST API

IF you want to complete disable WordPress REST API, only set `false` for the value.

```yaml
"rest-api": false
```

> WARNING: according to WordPress frequently asked questions in REST-API, You should not disable the REST API at all; doing so will break WordPress Admin functionality that depends on the API being active, ... [Read More](https://developer.wordpress.org/rest-api/frequently-asked-questions/#can-i-disable-the-rest-api) 


### Cookie

Set Prefix of the WordPress cookie. default is `wordpress`.

> WordPress cookie defined in [wp_cookie_constants](https://developer.wordpress.org/reference/functions/wp_cookie_constants/) function.

```yaml
"cookie": "wpcookie_",
```

### XML-RPC

Enable/Disable XML-RPC in WordPress. This parameter is a boolean variable. default is `true`.

```yaml
"xml-rpc": false,
```

### Constant

Working with PHP constant in wp-config.php file.

If you want to set a `boolean value` constant in the wp-config.php file:

```yaml
"constant": {
      "WP_DEGUB": "true",
      "SCRIPT_DEBUG": "false"
}
```

If you want to set a string value in the wp-config.php file:

```yaml
"constant": {
      "MY_CONSTANT_NAME": "'value'",
      "CUSTOM_USER_TABLE": "$table_prefix.'my_users'"
}
```

### Options

Working with WordPress Options table.

If you want to add/update the WordPress option with autoload=yes:

```yaml
"options": {
      "blogdescription": "WordPress site description",
      "posts_per_page": 14,
      "date_format": "Y-m-d",
      "my_new_option_name": "value"
}
```

If you want to add/update the WordPress option with custom autoload yes/no:

```yaml
 "options": {
      "option_name": {
        "value": "option_value",
        "autoload": "no"
      },
      "blogdescription": {
        "value": "WordPress site description",
        "autoload": "yes"
      }
 }
```

How to add/update an option that uses WordPress table prefix in the name? for example, if WordPress table prefix is `wp_` and we want to create option `wp_user_active` name:

 ```yaml
"options": {
      "[table-prefix]user_active": "disable",
      "[table-prefix]name": {
        "value": "value",
        "autoload": "no"
      }
    }
```

If you want to add/update the WordPress option with serializing values. WordPress Package management automatic convert array to serialized values:

```yaml
 "options": {
      "my_option_name": {
        "opt_key_1": "value",
        "opt_key_2": [
          "item_1",
          "item_2"
        ],
        "opt_key_3": "value"
      },
      "blogdescription": "WordPress site description"
    }
```

### Permalink

 > You can set the Custom Permalink structure in WordPress.

```yaml
 "permalink": {
      "common": "/%year%/%postname%/",
      "category": "categody_base",
      "tag": "/tag/"
    }
```

#### common

You can set Common Settings for WordPress Permalink.list of all Structure tag in WordPress by default: https://wordpress.org/support/article/using-permalinks/#structure-tags

For example: `/%year%/%monthnum%/%postname%/`

#### category and tag

You can set the category or tag base Permalink structure in WordPress that are prefixes used in URLs for category and tag archives.
Show example from WordPress Reference: https://wordpress.org/support/article/using-permalinks/#category-base-and-tag-base

### Admin

WordPress Admin User information.

```yaml
"admin": {
      "admin_user": "admin",
      "admin_pass": "user_password",
      "admin_email": "alain@site.com",
      "first_name": "Alain",
      "last_name": "Schlesser",
      "display_name": "Alain Schlesser",
      "meta": {
        "show_admin_bar_front": "false"
      }
    }
```

How to set admin_email or admin_pass without put in WordPress package Management for security?

You can use the [global parameters](https://github.com/wp-packagist/wp-packagist/wiki/Global-Parameters) in WordPress package management.

#### admin meta

meta parameter is an array contains user meta.

```yaml
"meta": {
        "show_admin_bar_front": "false",
        "admin_color": "fresh",
        "[table-prefix]cap": [
          "administrator"
        ],
        "meta_key_name": {
          "key_1": "value",
          "key_2": "value",
          "key_3": ["one", "two"]
        }
 }
```

### User

users parameter is a `Multidimensional Arrays` that contain the list of users in a WordPress site with the custom role.

| name   	| Description                                                                   	|
|--------	|-------------------------------------------------------------------------------	|
| user_login   	| username                                                     	|
| user_pass 	| User password (if you don,t set this parameter, WordPress package management uses global parameters.)	|
| user_email  	| User email                                                                	|
| role  	| User role slug, [show WordPress role list](https://wordpress.org/support/article/roles-and-capabilities/#summary-of-roles) (if you don,t set this parameter, WordPress package management uses `default_user_role` global parameters)                                                          	|
| first_name  	| User First name meta                                                          	|
| last_name  	| User Last name meta                                                          	|
| display_name  	| user display name                                                          	|
| meta  	| meta parameter is an array contains user meta.                                                          	|

If we want to create two users:

```yaml
"users": [
      {
        "user_login": "daniel",
        "user_pass": "user_password",
        "user_email": "daniel@site.com",
        "role": "author",
        "first_name": "Daniel",
        "last_name": "Bachhuber",
        "display_name": "Daniel Bachhuber",
        "meta": {
          "show_welcome_panel": 0,
          "show_admin_bar_front": "false"
        }
      },
      {
        "user_login": "gary",
        "user_email": "gary@site.com",
        "first_name": "Gary",
        "last_name": "Pendergast",
        "display_name": "Gary Pendergast"
      }
  ]
```

### Emoji

Enable/Disable WordPress Emojis. This parameter is a boolean variable. default is `true`.

```yaml
"emoji": false,
```

## Dir

> Change wp-content, themes, plugins, uploads WordPress directory name or path.

```yaml
"dir": {
    "wp-content": "/public",
    "plugins": "/addons",
    "themes": "themes",
    "uploads": "/file"
}
```

If you want to change the only Folder name, do not put a slash character at the beginning of the name, e.g. for change the theme folder name in the wp-content directory:

```yaml
"dir": {
    "themes": "template",
}
```

The new path of the folder from `public_html/wp-content/themes` to `public_html/wp-content/template`.

If you put the slash character, WordPress package management move directory according to the WordPress ROOT directory. e.g. we want to move the plugins folder in the Root directory and change the folder name to add-ons:

```yaml
"dir": {
    "plugins": "/addons",
}
```

The new path of the folder from `public_html/wp-content/plugins` to `public_html/addons`.

## MySQL

> Configure WordPress Database Settings.

```yaml
"mysql": {
    "db_host": "",
    "db_user": "",
    "db_password": "",
    "db_name": "",
    "db_charset": "utf8",
    "db_collate": "",
    "table_prefix": "wp_"
  }
```

- All Parameter's key name is case insensitive. for example `db_host` equivalent `DB_HOST`.
- WordPress Package management automatic creates a database with `db_name` value if is not exist.

#### Security

How to set a Database setting without put in WordPress package Management for security?

You can use the [global parameters](https://github.com/wp-packagist/wp-packagist/wiki/Global-parameters) in WordPress package management.


## Plugins

> WordPress plugins list.

```yaml
  "plugins": {
    "advanced-custom-fields": "latest",
    "woocommerce": "3.9.0",
    "elementor": {
      "version": "latest",
      "activate": false
    },
    "wp-statistics": "https://github.com/wp-statistics/wp-statistics/archive/12.6.12.zip",
    "plugin-slug": {
      "url": "https://site.com/plugin/name.zip",
      "activate": false
    }
  }
```

### Install plugin from WordPress Plugin Directory

If you want to install the last version of a plugin in WordPress and activate automatically use:

```yaml
"plugins": {
    "advanced-custom-fields": "latest"
}
```

- `advanced-custom-fields` is the plugin slug in WordPress Plugin Directory.[what is plugin slug?](https://github.com/wp-packagist/wp-packagist/wiki/Helper#what-is-plugintheme-slug)

- `latest` is a version of the Plugin.you can use `master` or `last` or `latest` or `*` word for install the last version of the plugin.

If you want to install the Custom version of a plugin in WordPress and activate automatically use:

```yaml
"plugins": {
    "woocommerce": "3.9.0"
}
```

If you want to only install the plugin and not activate automatically:

```yaml
"plugins": {
    "elementor": {
      "version": "latest",
      "activate": false
    },
    "wp-statistics": {
      "version": "12.6.8",
      "activate": true
    }
}
```

> You can use `wp pack help` command for getting information about any plugin in the WordPress Plugin directory.[Read More](https://github.com/wp-packagist/wp-packagist/wiki/Helper)

### Install plugin from Custom Zip Url

```yaml
"plugins": {
    "wp-statistics": "https://github.com/wp-statistics/wp-statistics/archive/12.6.12.zip",
    "plugin-slug": {
      "url": "https://site.com/plugin-file.zip",
      "activate": false
    }
}
```

- What is the plugin folder name when we install/update a plugin with a URL?
In the example above, after installing the plugin with `https://site.com/plugin-file.zip` URL. WordPress Package Management set `plugin-slug` as the dir plugin name.

For Example: 

```console
"plugins": {
    "dir-name": "https://site.com/custom-plugin.zip"
}
```

## Themes

> WordPress themes list.

```yaml
 "themes": {
    "astra": "*",
    "hello-elementor": "2.0.0",
    "my-theme": "https://github.com/Automattic/_s/archive/master.zip"
  }
```

### Install Theme from WordPress Theme Directory

If you want to add the last version of a theme in WordPress:

```yaml
"themes": {
    "astra": "*"
}
```

- `astra` is the theme slug in the WordPress Theme Directory.[what is theme slug?](https://github.com/wp-packagist/wp-packagist/wiki/Helper#what-is-plugintheme-slug)

- `*` is a version of the theme.you can use `master` or `last` or `latest` or `*` word for adding the last version of the theme.

If you want to add the Custom version of a theme in WordPress:

```yaml
"themes": {
    "hello-elementor": "2.0.0"
}
```

> You can use `wp pack help` command for getting information about any theme in the WordPress theme directory.[Read More](https://github.com/wp-packagist/wp-packagist/wiki/Helper)

#### How to active a theme after adding to WordPress?
The active theme defined in the `config` parameter at WordPress Package Management.[see](https://github.com/wp-packagist/wp-packagist/wiki/WordPress.json-Parameters#theme)

### Install theme from Custom Zip Url

```yaml
"themes": {
    "my-theme": "https://github.com/Automattic/_s/archive/master.zip"
}
```

> Install the theme from `https://github.com/Automattic/_s/archive/master.zip` URL and set `my-theme` as theme dir name in WordPress.


## Commands

> Run your `wp-cli` command or global command in the platform when WordPress is installed completely.

```yaml
  "commands": {
    "wp theme delete twentyfifteen": "wp-cli",
    "wp plugin delete hello": "wp-cli",
    "wp plugin delete akismet": "wp-cli",
    "wp theme delete twentysixteen": "wp-cli",
    "wp post delete 1": "wp-cli",
    "composer install": "wp-content/plugins/my-plugin-folder",
    "npm install": [
      "wp-content/themes/_s",
      "wp-content/plugins/my-plugin-folder"
    ]
  }
```

> Notice: Commands run from top to bottom.

### Run WP-CLI Command

```yaml
"commands": {
    "wp theme delete twentyfifteen": "wp-cli"
}
```

- You can set `wp-cli` or `wpcli` in value of parameter.
- List of WP-CLI prefix command that accepts in WordPress Package Management `wp-cli.phar` , `wp` , `wordpress` `wpcli.phar` , `wp-cli`,  `wpcli`.

### Run Global Command in Platform

if you run a command in custom dir:

```yaml
"commands": {
    "composer install": "wp-content/plugins/my-plugin-folder",
}
```

After installing, WordPress package management run `composer install` command in the `wp-content/plugins/my-plugin-folder` path.

You can also run a command in multiple dir:

```yaml
"commands": {
     "npm install": [
      "wp-content/themes/_s",
      "wp-content/plugins/my-plugin-folder"
    ]
}
```

After installing, WordPress package management run `npm install` command in the `wp-content/themes/_s` and `wp-content/plugins/my-plugin-folder` dir.

- Use the cross-platform [`wp pack tools`](https://github.com/wp-packagist/wp-packagist/wiki/Tools-Command) command to work on files like deleting or moving.