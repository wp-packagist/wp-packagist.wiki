Create WordPress Package File (wordpress.json):

`
wp init
`

List of argument:

| Argument         	| Description                                    	| Example                                        	| Default Value    	| Use global config                              	|
|------------------	|------------------------------------------------	|------------------------------------------------	|------------------	|------------------------------------------------	|
| title          	| The title of the new site.                     	| My Site Title                                  	| blog             	| -                                              	|
| url            	| The address of the new site.                   	| https://site.com or http://localhost/wordpress 	| -                	| -                                              	|
| admin_user     	| The name of the admin user.                    	| admin or management                            	| admin            	| If set empty, use `admin_user` global config.  	|
| admin_email    	| The email address for the admin user.          	| email@example.com                              	| info@example.com 	| If set empty, use `admin_email` global config. 	|
| admin_pass     	| The password for the admin user.               	| mynewpassword                                  	| admin            	| If set empty, use `admin_pass` global config.  	|
| db_host        	| Database host server e.g localhost, 127.0.0.1. 	| localhost                                      	| localhost        	| If set empty, use `db_host` global config.     	|
| db_user        	| Database username.                             	| root                                           	| root             	| If set empty, use `db_user` global config.     	|
| db_password    	| Mysql server password.                         	| mydbpassword                                   	| `empty string`   	| If set empty, use `db_password` global config. 	|
| db_name        	| Database name.                                 	| databaseName                                   	| wordpress        	| If set empty, use `db_name` global config.     	|
| table_prefix   	| Database table prefix.                         	| kh_                                            	| wp_              	| -                                              	|
| locale         	| Wordpress language.                            	| fa_IR                                          	| en_US            	| -                                              	|
| wp_content_dir 	| wp-content dir path.                           	| /public/                                       	| `empty string`   	| -                                              	|
| plugins_dir    	| plugins dir path.                              	| /wp-content/addOns                             	| `empty string`   	| -                                              	|
| uploads_dir    	| uploads dir path.                              	| /files/                                        	| `empty string`   	| -                                              	|
| themes_dir     	| themes dir path.                               	| /template/                                     	| `empty string`   	| -                                              	|
| multisite      	| install WordPress Multisite.                   	| y=Yes or n=No                                  	| n                	| -                                              	|
