For development, Docker Compose is the only supported approach to ensure
developers are running a consistent environment, including the precise Apache
configuration, application versions, etc.

Quick setup
---

For typical development, copy and modify the overrides, and start up the docker stack:

```bash
    cp docker-compose.override.yml-example docker-compose.override.yml
    vim docker-compose.override.yml
    docker-compose up
```

*You really should read and edit the override - it's mostly there to show what you **can** do, not necessarily what you **should** do.  The mysql config is good, but pinning to an old version of RAIS is probably not what you want.*

If you switch branches a lot, or check out the wrong branch, you can have some super-crazy residual data problems.  As we do development, we change the docker image configuration, switch out versions of Python libraries, etc.  For a fully fresh start, do this:

```bash
    docker-compose down -v --rmi local
    # If you want to truly start fresh, do this instead
    # docker-compose down -v --rmi all

    # This ENV directory holds all the cached python libs
    sudo rm ENV/ -rf

    # Check out the latest git tag - not the "dev" branch, and not even "master".  The latest tag is usually the last items when you sort tags by version:
    git tag | sort -V
    git checkout xxxxx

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

You should be able to develop the application as normal i.e. make feature
branches etc.  When ready, make a pull request.  To test a pull request simply
pull the remote feature branch (again, as normal) and run `docker-compose down`
followed by your preferred command to start the services.

Common ONI Docker commands
---

Make sure you're familiar with our common list of commands, detailed in our
[[Docker Examples]] page.
