Create WordPress Package File (wordpress.json):

```console
wp init
```

List of argument:

| Argument         	| Description                                    	| Example                                        	| Default Value    	| Use Global Config                              	|
|------------------	|------------------------------------------------	|------------------------------------------------	|------------------	|------------------------------------------------	|
| title          	| The title of the new site.                     	| My Site Title                                  	| blog             	| -                                              	|
| url            	| The address of the new site.                   	| https://site.com or http://localhost/wordpress 	| -                	| -                                              	|
| admin_user     	| The name of the admin user.                    	| admin or management                            	| admin            	| YES  	|
| admin_email    	| The email address for the admin user.          	| email@example.com                              	| info@example.com 	| YES 	|
| admin_pass     	| The password for the admin user.               	| mynewpassword                                  	| admin            	| YES  	|
| db_host        	| Database host server e.g localhost, 127.0.0.1. 	| localhost                                      	| localhost        	| YES     	|
| db_user        	| Database username.                             	| root                                           	| root             	| YES     	|
| db_password    	| Mysql server password.                         	| mydbpassword                                   	| `empty string`   	| YES 	|
| db_name        	| Database name.                                 	| databaseName                                   	| wordpress        	| YES     	|
| table_prefix   	| Database table prefix.                         	| kh_                                            	| wp_              	| -                                              	|
| locale         	| Wordpress language.                            	| fa_IR                                          	| en_US            	| -                                              	|
| wp_content_dir 	| wp-content dir path.                           	| /public                                      	| `empty string`   	| -                                              	|
| plugins_dir    	| plugins dir path.                              	| /wp-content/plugins/                           	| `empty string`   	| -                                              	|
| uploads_dir    	| uploads dir path.                              	| /files                                    	| `empty string`   	| -                                              	|
| themes_dir     	| themes dir path.                               	| /template                                     	| `empty string`   	| -                                              	|
| multisite      	| install WordPress Multisite.                   	| y=Yes or n=No                                  	| n                	| -                                              	|

