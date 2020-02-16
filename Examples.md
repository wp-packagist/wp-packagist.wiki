### Basic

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
        "DB_NAME": "database_name",
        "table_prefix": "wp_"
    }
}
```

- WordPress Package management automatically creates your Database [DB_NAME] in the installing process, if not exist.
- For Security Database password and admin user data, You can use [global parameters](https://github.com/wp-packagist/wp-packagist/wiki/Global-parameters) in WordPress Package Management.



