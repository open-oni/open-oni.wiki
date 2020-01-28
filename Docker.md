**MARKED FOR DELETION PENDING v1.0 LAUNCH**

For development, Docker Compose is the only supported approach to ensure
developers are running a consistent environment, including the precise Apache
configuration, application versions, etc.

Quick setup
---

For typical development, clone the `dev` branch, then copy and modify the
overrides and start up the Docker stack:

```bash
cp docker-compose.override.yml-example docker-compose.override.yml
vim docker-compose.override.yml
docker-compose up
```

*You really should read and edit the override - it's mostly there to show what
you **can** do, not necessarily what you **should** do.  The mysql config is
good, but pinning to an old version of RAIS is probably not what you want.*

If you switch branches a lot, or check out the wrong branch, you can have some
super-crazy residual data problems.  As we do development, we change the docker
image configuration, switch out versions of Python libraries, etc.  For a fully
fresh start, do this:

```bash
docker-compose down -v --rmi local
# If you want to truly start fresh, do this instead
# docker-compose down -v --rmi all

# This ENV directory holds all the cached python libs
sudo rm ENV/ -rf

# Triple-check your overrides!
vim docker-compose.override.yml
docker-compose up -d
docker-compose logs -f
```

### Overriding URL and ports

If you need to put the app on a custom URL for demoing purposes or something,
you can set the `APP_URL` environment variable.  You can also customize the
port with the `HTTPPORT` environment variable.  When you do this, you have to
make sure you restart the whole stack, as the RAIS container needs to know its
IIIF root URL in order to supply the right values when it's queried for an
image's information.

    docker-compose down
    export APP_URL=http://192.168.0.5
    export HTTPPORT=8080
    docker-compose up

Additionally, if you're running a local database and its port conflicts with
the one docker uses, you can change the local port it exposes via the
`RDBMSPORT` environment variable.

### Startup delays?

The first time you run `docker-compose up`, you'll be downloading images and
Python packages, so it may take a long time, but subsequent runs will be much
faster.

### Logs

If you only care about watching the web service's apache logs, this may be more
useful: `docker-compose up web`.  And if you want the services to run in the
background without following logs: `docker-compose up -d`.

When services are running in the background, logs are always available via
`docker-compose logs` or `docker-compose logs [service name, such as "web"]`

Workflow
---

Make sure you're familiar with our common list of commands, detailed in our
[[Docker Examples]] page.

### Contributing

You should be able to develop the application as normal by making feature
branches off of the `dev` branch.

See our [[Contribute]] documentation for details on the workflow and running
the automated tests.

### Reviewing

To test a pull request, you can often simply run `docker-compose down` followed
by `docker-compose up`.  However, this *may not do what you want*.  In many
cases the code changes are significant enough that you really need to run ONI
"from scratch".  You can do this by destroying all your volumes, your `ENV`
directory, and rebuilding the docker image.

This can be painful to do regularly.  As such, you should consider having a
"clean" ONI checkout instead of testing PRs on your in-development clone:

```bash
git clone https://github.com/open-oni/open-oni.git cleanoni
cd cleanoni
git checkout <branch>
docker-compose build
docker-compose up
```

The `build` step may not seem necessary if you've built the ONI image recently,
but it can be *critical* when testing some PRs.  Sometimes we change packages
at the OS level, and failing to rebuild the image will mean testing against an
obsolete setup!
