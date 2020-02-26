## Basic

```yml
{
    "core": {
        "version": "latest",
        "locale": "en_US",
        "network": false
    },
    "config": {
        "url": "http://site.com",
        "title": "New WordPress Site",
        "admin": {
            "admin_user": "admin",
            "admin_email": "admin@site.com",
            "admin_pass": "admin"
        }
    },
    "mysql": {
        "DB_HOST": "localhost",
        "DB_USER": "root",
        "DB_PASSWORD": "",
        "DB_NAME": "wordpress",
        "table_prefix": "wp_"
    }
}
```

- WordPress Package management automatically creates your Database [DB_NAME] in the installing process, if not exist.
- For Security Database password and admin user data, You can use [global parameters](https://github.com/wp-packagist/wp-packagist/wiki/Global-parameters) in WordPress Package Management.

## Change Directory Structure With Custom Language and Permalink

```yml
{
    "core": {
        "version": "latest",
        "locale": "fa_IR",
        "network": false
    },
    "config": {
        "url": "http://site.com",
        "title": "New WordPress Site",
        "timezone": "Asia/Tehran",
        "admin": {
            "admin_user": "admin",
            "admin_email": "admin@site.com",
            "admin_pass": "admin"
        },
        "constant": {
            "WP_DEGUB": "true"
        },
        "permalink": {
            "common": "/%year%/%postname%/",
            "category": "cat"
        }
    },
    "dir": {
        "wp-content": "/public",
        "plugins": "/addons",
        "themes": "template",
        "uploads": "/file"
    },
    "mysql": {
        "DB_HOST": "localhost",
        "DB_USER": "root",
        "DB_PASSWORD": "",
        "DB_NAME": "wordpress",
        "table_prefix": "wp_"
    }
}
```

## Install Custom Plugins and Remove Default Plugin

```yml
{
    "core": {
        "version": "latest",
        "locale": "en_US",
        "network": false
    },
    "config": {
        "url": "http://site.com",
        "title": "New WordPress Site",
        "admin": {
            "admin_user": "admin",
            "admin_email": "admin@site.com",
            "admin_pass": "admin",
            "meta": {
                "show_admin_bar_front": "false"
            }
        },
        "constant": {
            "WP_DEGUB": "true"
        },
        "permalink": {
            "common": "/%postname%/"
        }
    },
    "dir": {
        "plugins": "/extensions"
    },
    "mysql": {
        "DB_HOST": "localhost",
        "DB_USER": "root",
        "DB_PASSWORD": "",
        "DB_NAME": "wordpress",
        "table_prefix": "wp_"
    },
    "plugins": {
        "advanced-custom-fields": "latest",
        "woocommerce": "3.9.0",
        "contact-form-7": "latest",
        "classic-editor": {
          "version": "latest",
          "activate": false
        },
        "wp-statistics": "https://github.com/wp-statistics/wp-statistics/archive/12.6.12.zip",
        "redis-cache": {
            "url": "https://github.com/tillkruss/redis-cache/archive/1.5.6.zip",
            "activate": false
        }
    },
    "commands": {
        "wp plugin delete hello": "wp-cli",
        "wp plugin delete akismet": "wp-cli",
        "wp post delete 1": "wp-cli"
    }
}
```

## Start Your Own Plugin Boilerplate for Developer

```yml
{
    "core": {
        "version": "latest",
        "locale": "en_US",
        "network": false
    },
    "config": {
        "url": "http://site.com",
        "title": "New WordPress Site",
        "theme": "astra",
        "admin": {
            "admin_user": "admin",
            "admin_email": "admin@site.com",
            "admin_pass": "admin"
        },
        "users": [
            {
              "user_login": "daniel",
              "user_pass": "daniel123",
              "user_email": "daniel@site.com",
              "role": "author",
              "first_name": "Daniel",
              "last_name": "Bachhuber",
              "display_name": "Daniel Bachhuber",
              "meta": {
                "show_admin_bar_front": "false"
              }
            }
        ],
        "constant": {
            "WP_DEGUB": "true",
            "SCRIPT_DEBUG": "true"
        },
        "permalink": {
            "common": "/%postname%/"
        }
    },
    "mysql": {
        "DB_HOST": "localhost",
        "DB_USER": "root",
        "DB_PASSWORD": "",
        "DB_NAME": "wordpress",
        "table_prefix": "wp_"
    },
    "plugins": {
        "query-monitor": "latest",
        "wp-user-panel": {
            "url": "https://github.com/mehrshaddarzi/WordPress-Plugin-Boilerplate/archive/master.zip",
            "activate": false
        }
    },
    "themes": {
        "astra": "latest"
    },
    "commands": {
        "wp plugin delete hello": "wp-cli",
        "wp plugin delete akismet": "wp-cli",
        "wp pack tools find-replace-files-name wp-content/plugins/wp-user-panel --find=plugin-name --replace=wp-user-panel --extension=php,js,css": "wp-cli",
        "wp pack tools find-replace-files wp-content/plugins/wp-user-panel --find=PLUGIN_NAME_,Plugin_Name,plugin-name,plugin_name --replace=WP_USER_PANEL_,WP_User_Panel,wp-user-panel,wp_user_panel --extension=php,js,css": "wp-cli"
    }
}
```

## Install WordPress Multisite Network

```yml
{
    "core": {
        "version": "latest",
        "locale": "en_US",
        "network": {
            "subdomain": true,
            "sites": [
              {
                "slug": "blog",
                "public": true,
                "email": "blog@site.com",
                "title": "Video Blog"
              },
              {
                "sLug": "news",
                "public": false,
                "email": "news@site.com",
                "title": "News WebSite"
              }
            ]
          }
    },
    "config": {
        "url": "http://site.com",
        "title": "New WordPress Site",
        "admin": {
            "admin_user": "admin",
            "admin_email": "admin@site.com",
            "admin_pass": "admin"
        },
        "users": [
            {
              "user_login": "daniel",
              "user_pass": "daniel123",
              "user_email": "daniel@site.com",
              "role": "author",
              "first_name": "Daniel",
              "last_name": "Bachhuber",
              "display_name": "Daniel Bachhuber",
              "meta": {
                "show_admin_bar_front": "false"
              }
            }
        ]
    },
    "mysql": {
        "DB_HOST": "localhost",
        "DB_USER": "root",
        "DB_PASSWORD": "",
        "DB_NAME": "wordpress",
        "table_prefix": "wp_"
    },
    "plugins": {
        "contact-form-7": "latest"
    },
    "commands": {
        "wp plugin delete hello": "wp-cli"
    }
}
```
