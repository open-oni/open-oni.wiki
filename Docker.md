For development, Docker Compose is the only supported approach to ensure
developers are running a consistent environment, including the precise Apache
configuration, application versions, etc.

Quick setup
---

First, please set `APP_URL` to the public URL for your open-oni instance, for
example:

    export APP_URL=http://oregonnews.uoregon.edu

You may want to put that in your `~/.profile` or equivalent so you don't forget
to set it.

If you're just doing local development and don't need to expose things to
anybody (for a demo, for instance), this will usually suffice:

    export APP_URL=http://localhost

Now you just start up the docker stack:

    docker-compose up

If you need to put the app on a custom port, rather than port 80, you can set
`HTTPPORT` to any valid port number.  If, for instance, you need the app to run
on some internal IP address and listen on port 8080, you would do this:

    export APP_URL=http://192.168.0.5
    export HTTPPORT=8080
    docker-compose up

The first time you run this, you'll be downloading images and Python packages,
so it may take a long time, but subsequent runs will be much faster.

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
