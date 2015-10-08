This is a *work in progress*.  Requested by @vanderheyde.

There's a fork of django-phpbb with necessary changes here: https://github.com/evecm/django-phpbb

`pip install git+https://github.com/evecm/django-phpbb.git`

vi your instance settings.py and add:

```
PHPBB_TABLE_PREFIX='phpbb_'
AUTHENTICATION_BACKENDS = (
    'phpbb.backends.PhpbbBackend',
    'django.contrib.auth.backends.ModelBackend',
)
```

NOTE: Phpbb and ECM must use the SAME DATABASE.

Follow directions at https://github.com/evecm/django-phpbb#adding-phpbb3-authentication-backend to add this to your ECM settings.py.

Next steps?