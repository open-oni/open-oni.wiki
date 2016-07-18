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

**Note**: If you have a setting in `/etc/openoni.ini` that conflicts with one in
`settings_local.py`, whatever is in the "INI" file will take precedence.  This
isn't intuitive, and we're hoping to change it in the future.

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
- DATABASES: This must be a dictionary containing your django database
  settings.  It may be easier to use the simpler `openoni.ini` file for
  database settings.
- SECRET_KEY: This must be a very random string and kept completely secure.
  It's safest to put this into `openoni.ini` and use something like `cat
  /dev/urandom | tr -dc 'a-zA-Z0-9' | head -c 80` to generate it.
- INSTALLED_APPS: If you override openoni.core for theming, add your app above
  openoni.core so it gets priority.
- IS_PRODUCTION: Set to true in production
- LOG_LOCATION: Set to a directory which will contain various logs from
  management tasks (such as load_batch, purge_batch, etc)
- RESIZE_SERVER and TILE_SERVER: These need to point at an IIIF server for
  newspaper images to work.  See the Docker setup for an example of using
  Apache rules and a RAIS server for this.
- THUMBNAIL_WIDTH: leave this alone unless you're changing the theme, otherwise
  your thumbnails might not fit well
- USE_TIFF: Set to True if you don't want to serve the JP2 files.  Be aware
  that while the TIFFs are faster, but consume a significant amount of RAM.
- SOLR: Set to the full URL of your Solr server
- BASE_URL: The full URL to the site, such as "http://oregonnews.uoregon.edu".
  This must be a full URL, including the "http://" and the port number if
  you're running on a non-standard port.
- SITE_TITLE: A short description for the site, such as "Open ONI"
- PROJECT_NAME: A slightly longer description for the site, such as "Open Online Newspaper Initiative"

### Docker

The Docker setup automatically deals with configuration of things like the
database server, generating a secret key, etc.  You can override some settings
just by having a `settings_local.py` in your development directory, much as you
would if you deployed to production, but most of the time you shouldn't have to
do any overrides since the docker setup is built for ease of development.
