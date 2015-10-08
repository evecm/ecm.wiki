This is a way to let users log into your ECM instance with their phpBB with Cyerus's EVE API mod credentials.

There's a fork of django-phpbb with necessary changes here: https://github.com/evecm/django-phpbb
Install it on your machine:

`pip install -e git+https://github.com/evecm/django-phpbb.git`

Edit your instance settings.py and add:

```
PHPBB_TABLE_PREFIX='phpbb_' # < change if needed
AUTHENTICATION_BACKENDS = (
    'phpbb.backends.PhpbbBackend',
    'django.contrib.auth.backends.ModelBackend',
)
```

**NOTE: Phpbb and ECM must use the SAME DATABASE.**

The default PhpBB API keys don't have enough information for ECM.  In the phpBB/eve admin control panel, select AccessMask (very bottom option) and add under Private Information "yes" for Character Sheet and Character Info.

Users can now login to ECM with their exact, case sensitive, phpBB login name/password.  Their API key is copied over to ECM and their char information will be kept up to date.
