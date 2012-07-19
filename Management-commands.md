Management commands
===================

django-usertools comes with a number of additional django-admin.py management commands, detailed below.

syncgroups
----------

Create or maintain the set of default administrations groups. Can be safely run multiple times.

```
django-admin.py syncgroups
```

The syncgroups command sets up two default administration groups:

*   **Administrators:** Users with the right to edit everything.
*   **Editors:** Users with the right to edit everything except Group and User models.