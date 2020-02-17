> After Install WordPress with WordPress Package Management, You Can Apply changes in WordPress site on changes in WordPress Package Management parameters.

```console
wp pack update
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

### List of parameters that are supported in the update command [v1.0.0]

<ul>
  <li>Core
    <ul>
    <li>version</li>
    <li>locale</li>
    <li>network</li>
    </ul>
  </li>
  <li>Config
    <ul>
    <li>url</li>
    <li>title</li>
    <li>theme</li>
<li>theme</li>
<li>theme</li>
<li>theme</li>
<li>theme</li>
<li>theme</li>
<li>theme</li>
<li>theme</li>
<li>theme</li>
<li>theme</li>
<li>theme</li>
    </ul>
  </li>



</ul>




