Configuring Open ONI
---

Unlike a vanilla django installation, our `settings.py` is not where all
settings are stored.  This file actually combines the defaults
(`settings_base.py`) with overrides from two possible sources:
`settings_local.py` and `/etc/openoni.ini`.

To get started, open the file `settings_base.py`
([settings_base.py](https://github.com/open-oni/open-oni/blob/master/settings_base.py)),
and look at the settings closely.  Most of them can be left alone for simple
installations, but it's helpful to familiarize yourself with them so you know
what makes sense for your site.  All settings should have decent comments to
help you know what to change and how.  Any settings you don't understand should
be left alone.

### settings_local.py

Many site customizations can be done by creating `settings_local.py` in the
same location you find `settings_base.py`, and overriding values.

Overrides are simple - you just redefine a value.  For example, you could do a
simple change to enable TIFFs by putting this line into your
`settings_local.py`:

```python
USE_TIFF = True
```

Or you could do something more complex like adding an app to override the core
app:

```python
# Add "mytheme" app to the beginning of the installed apps list so it takes
# precedence over the core app
INSTALLED_APPS = ('openoni.mytheme',) + INSTALLED_APPS
```

### /etc/openoni.ini

Some settings can be overridden in `/etc/openoni.ini`, which can be more secure
for installations which want key pieces of configuration to live outside the
application's root, such as the secret key or database password.

An example file is provided in our repository:
[conf/openoni.ini](https://github.com/open-oni/open-oni/blob/master/conf/openoni.ini)

### What to override

The following settings need to be reviewed and possibly changed:

- DEBUG: Set this to `False` for a production application
- TIME_ZONE: Set this to a valid timezone string.  See [wikipedia's list of
  valid names](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).
- ...
