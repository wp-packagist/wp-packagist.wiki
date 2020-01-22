> Uninstall WordPress Site.

IF you want to remove complete WordPress site contain database and WordPress files:

```console
wp uninstall
```

- The `wordpress.json` file will not be deleted after the uninstalling process.

### Get Backup Before Uninstalling

WordPress Package Management can get Full Backup from database and WordPress files before uninstalling:

```console
wp uninstall --backup
```

- this command first gets `SQL` backup file from the database and `Zip Archive` file from WordPress, then start uninstalling process.

### Get back only from Database

You can use WP-CLI DB Command to get backup from the database:

```console
wp db export
```

Documention: https://developer.wordpress.org/cli/commands/db/export/

### Upload WordPress backup in Google Drive

If you want to get backup from WordPress in Cloud Storage e.g. Google Drive, Use `wp-cli-gdrive-command` Package. [Read More](https://github.com/wp-packagist/wp-cli-gdrive-command)

```console
wp gdrive upload backup.zip
```

Documention: https://github.com/wp-packagist/wp-cli-gdrive-command/

