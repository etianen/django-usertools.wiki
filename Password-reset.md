django-usertools provides an optional password reset feature for the admin site. This allows admin users to reset forgotten passwords without the help of another administrator.

## Enabling the feature

Add the following line to your `urls.py` file. This should should go above any other Django admin URLs in your urlconf:

``` python
# Admin password reset.
url(r"admin/", include("usertools.urls")),
```

Once installed, you should see a forgotton password link on your admin login form.
