WordPress Package management file has a `JSON Structure` that includes the following sections:

| name     	| Description                                                                                                                   	|
|----------	|-------------------------------------------------------------------------------------------------------------------------------	|
| core     	| Basic value of WordPress Core include [WordPress version , language, MultiSite or non-Multisite, list of all blogs WordPress] 	|
| config   	|  sdsdsdsd                                                                                                                             	|
| dir      	|   dsd                                                                                                                            	|
| mysql    	|    dsd                                                                                                                           	|
| plugins  	|   dsd                                                                                                                            	|
| themes   	|   dsds                                                                                                                            	|
| commands 	|  dsdsd                                                                                                                             	|



## Core

```json
"core": {
    "version": "latest",
    "locale": "en_US",
    "network": false,
  }
```

### version

> The set version of WordPress.

#### Last Version
If you want to install the last version of WordPress, use `master` or `latest` or `last` or `*` value for the version parameter.

```json
"version": "master" 
```

#### Nightly Version
If you want to install the nightly version of WordPress, use `nightly` value for the version parameter.

```json
"version": "nightly" 
```

#### Custom Version
If you want to install the custom version of WordPress, use the version of WordPress value for the version parameter.

```json
"version": "5.1.4" 
```

How to get the list of WordPress Version?

use `wp pack help` command. [read more](https://github.com/wp-packagist/wp-packagist/wiki/Helper)





