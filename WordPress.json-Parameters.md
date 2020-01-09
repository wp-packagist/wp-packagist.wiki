WordPress Package management file has a `JSON Structure` that includes the following sections:

| name     	| Description                                                                                                                   	|
|----------	|-------------------------------------------------------------------------------------------------------------------------------	|
| [core](https://github.com/wp-packagist/wp-packagist/wiki/WordPress.json-Parameters#core)     	| WordPress Core Config, include WordPress version, language, MultiSite or non-Multisite, list of all blogs WordPress (Required) 	|
| config   	|  WordPress Site Options, include Site Title and URL, Information of admin account, List of WordPress User, Constant in the wp-config.php file, WordPress options table, WordPress Cookie prefix, set the custom config for WordPress REST-API, WordPress timezone, Active WordPress theme name, WordPress Permalink structure   - (Required)                                                                                                                           	|
| dir      	|   dsd                                                                                                                            	|
| mysql    	|    dsd                                                                                                                           	|
| plugins  	|   dsd                                                                                                                            	|
| themes   	|   dsds                                                                                                                            	|
| commands 	|  dsdsd                                                                                                                             	|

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

for example, change WordPress language to Persian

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

