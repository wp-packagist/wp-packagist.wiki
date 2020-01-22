By Global parameters, you can set values by default in the WordPress package management that will be automatically used in wordpress.json file.

Global variables have two main advantages:
1) Information security is maintained in the package. Because there are no values like the other password in the wordpress.json file.
2) Avoid duplicating data for use in different packages. For example, you do not need to enter `DB_HOST` values for each website you create with WordPress Package Management.

### List Of Global Parameters in WordPress Package Management

| name        	| description 	|
|-------------	|-------------	|
| db_host     	|       Set default DB_HOST in WordPress      	|
| db_user     	|       Set default DB_USER in WordPress      	|
| db_password 	|       Set default DB_PASSWORD in WordPress     	|
| db_name     	|       Set default DB_NAME in WordPress      	|
| admin_email 	|       Set default email for Admin User in WordPress      	|
| admin_pass  	|       Set default password for Admin User in WordPress      	|
| admin_user  	|       Set default Username(user_login) for Admin User in WordPress      	|
| user_pass   	|       Set default password for WordPress Users that defined in `users` parameters.      	|

### How To set global parameters value

We are Using `wp-cli-global-config-command` Package for setting global Parameters in WordPress Package Management.
[Read More](https://github.com/wp-packagist/wp-cli-global-config-command)

Documention: https://github.com/wp-packagist/wp-cli-global-config-command

For Example:

```console
wp global-config set db_host localhost
```

IF you want to set a global value in Local Config File (wp-cli.yml):

```console
wp global-config set admin_user daniel --local
```

```console
wp global-config set admin_pass 123456789
```

For Show All List Of global Parameters:

```console
wp global-config list
```