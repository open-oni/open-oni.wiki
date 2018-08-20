## Theming

Unless if you are happy with the out-of-the-box Open ONI look, you will probably want a theme!  Open ONI ships with a default theme (`themes/default`) that you may want to refer to while you work on your own.

Quick reference!  Update static files (CSS, images, etc) after making changes in the docker dev environment:

```
docker exec -it openoni-dev manage collectstatic --noinput
```

Collected static files are stored in the .static-files directory

- [Create a New Theme](#create-a-new-theme)
- [Customizing Your Theme](#customizing-your-theme)

You may also want to view the documentation on adding plugins like a map and "on this day" sections, found [here](https://github.com/open-oni/open-oni/wiki/Plugins).

### Create a New Theme

You will want to copy the default them to start your own new theme!

```
cp -r themes/default themes/<your-theme-name>
```

You may base your theme on top of the existing default theme by including them both, or you may prefer just to start entirely from scratch.  Open `onisite/settings_local.py` and paste in the following, changing `your-theme-name` and removing `themes.default` if you do not wish to build your theme on top of it.

```
INSTALLED_APPS = (
    'django.contrib.humanize',
    'django.contrib.staticfiles',

    'themes.your-theme-name',
    'themes.default',
    'core',
)
```

Go ahead and edit `themes/<your-theme-name>/templates/home.html` and the changes should show up when you restart your app!

### Customize Your Theme

There are a number of ways to customize your theme, from images to CSS to content.  Let's talk a little about templates, first.

Django is set up with templates like `home.html`.  They are chained together so that one template might have the header and footer information, and then next template down will fill content in between the header and footer.  This makes it easier to only change one part of the application when you need to update your footer, rather than having to edit every file in Open ONI.  You can view all the templates and sub-templates at `core/templates`.

Sometimes, you need to override an entire sub-template.  For example, your About page's content is probably not going to be like anybody else's, so it makes sense to copy `core/templates/about.html` into your own theme at `themes/<your-theme-name>/templates/about.html` and change the text.

Most of the time, though, you only need to change little things about the existing templates.  That's what the `__overrides.html` file is for!  Let's walk through an example.  Let's say you want to change your footer.  You found the existing footer in `core/templates/__base.html` but you should **never edit core** so you need to override it.  Fortunately, the footer is surrounded by a "block."

```
{% block footer %}
    <div id="footer">
        <div class="container">
          <p>{{site_title}}</p>
          <p>Site created using <a href="https://github.com/open-oni/open-oni">open-oni</a> software, built off the Library of Congress's <a href="https://github.com/LibraryofCongress/chronam">chronam</a>.</p>
        </div>
    </div>
{% endblock footer %}
```

That block "footer" code is very convenient, because it means that we can define our own block in the overrides and we don't have to change anything in core, nor copy the entire `__base.html` file into our theme!

Open up `themes/<your-theme-name>/templates/__overrides.html`.  Now you can copy in the `{% block footer %} {% endblock footer %} code and put anything you like in it.

```
{% block footer %}
  Put your own HTML code in here!!!
{% endblock footer %}
```

TODO CSS customization