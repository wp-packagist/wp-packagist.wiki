> After Install WordPress with WordPress Package Management, You Can Apply changes in WordPress site on changes in WordPress Package Management parameters.

```console
wp pack update <key>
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

Then run the command: `wp pack update locale`.

### The list of keys that support update command in v1.0.0

<details>
<summary>
<strong>version</strong>
</summary>
Change WordPress Version
</details>




