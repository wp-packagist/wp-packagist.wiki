> After Install WordPress with WordPress Package Management, You Can Apply changes in WordPress site on changes in WordPress Package Management parameters.

```console
wp update
```

For example, if you want to change the language of the WordPress site from en_US to fa_IR.
First, edit the language parameter:

```yml
    "core": {
        ...
        "locale": "fa_IR",
        ...
    },
```

Then run the command: `wp pack update`.

### List of parameters that are supported in the update command [v1.2.0]

<ul>
  <li>Core
    <ul>
    <li>version ✔</li>
    <li>locale ✔</li>
    <li>network <ul>
    <li>Convert single site to multi-site ✔</li>
    <li>Add/Update/Remove Blogs in multi-site ✖️</li>
    <li>Subdomain ✔</li>
    <li>Convert Multi-site to Single Site ✖️</li>
    </ul></li>
    </ul>
  </li>
  <li>Config
    <ul>
<li>url  <ul>
    <li>Single Site ✔</li>
    <li>Multi-site ✖️</li>
    </ul></li>
<li>title ✔</li>
<li>theme ✔</li>
<li>timezone ✔</li>
<li>rest-api ✔</li>
<li>cookie ✔</li>
<li>xml-rpc ✔</li>
<li>constant ✔</li>
<li>options ✔</li>
<li>permalink ✔</li>
<li>admin ✔</li>
<li>users ✔</li>
<li>emoji ✔</li>
    </ul>
  </li>
<li>dir 
 <ul>
<li>wp-content ✔</li>
<li>plugins ✔</li>
<li>themes ✔</li>
<li>uploads ✔</li>
    </ul>
</li>
<li>mysql  
<ul>
<li>db_host ✔</li>
<li>db_user ✔</li>
<li>db_password ✔</li>
<li>db_name ✔</li>
<li>db_charset ✔</li>
<li>db_collate ✔</li>
<li>table_prefix ✔ <span style="font-size:15px">(Thanks to <a href="https://github.com/iandunn" target="_blank">@iandunn</a> for 'wp-cli-rename-db-prefix' package)</span></li>
    </ul></li>
<li>plugins ✔</li>
<li>themes ✔</li>
</ul>

> 'commands' parameter in wordpress.json file will not run again after `wp pack update`.

We are completing this list on this issue: https://github.com/wp-packagist/wp-packagist/issues/7
