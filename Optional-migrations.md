django-usertools provides an optional set of migrations for the `auth.User` model that set the length of the `username` field to 75. This is very useful, since it allows email addresses to be used as usernames.

If this migration is used in your project, then all relevant forms will be patched to take into account the new length of the `username` field.

## Using the migration

To use the migration in your project, first make sure that you've installed [South](http://south.aeracode.org/), then simply add this setting to you `settings.py` file:

```python
SOUTH_MIGRATION_MODULES = {
    "auth": "usertools.migrations_auth",
}
```

You can then run `syncdb` and `migrate` on your project to create your database and apply the migrations.

**Important:**  If you've already run `syncdb` for your project, then you'll need to apply these migrations using the following django management commands:

```
./manage.py migrate auth --fake 0001
./manage.py migrate auth
```