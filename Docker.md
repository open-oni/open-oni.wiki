For development, Docker is the only supported approach to ensure developers are
running a consistent environment, including the precise Apache configuration,
application versions, etc.

### Quick setup

First, please set `APP_URL` to the public URL for your open-oni instance, for
example:

    export APP_URL=http://oregonnews.uoregon.edu

You may want to put that in your `~/.profile` or equivalent so you don't forget
to set it.  If you are using docker-machine, you can look up your IP with `docker-machine ls` and then add it:

    export APP_URL=http://192.168.99.100

Now run `./docker/dev.sh` from the root of this project.  This will
set up all the containers in order, and make sure the app is ready to run.

For users who can't (or don't want to) use port 80, the environment
variable `DOCKERPORT` will override the default of using port 80.  If you do this, however, you need to make sure your APP_URL reflects it, e.g., `export APP_URL=http://192.168.99.100:8080`

Workflow
---

You should be able to develop the application as normal i.e. make feature
branches etc.  When ready, make a pull request.  To test a pull request simply
pull the remote feature branch (again, as normal) and run the container
including the appropriate volume mount. Using Docker shouldn't change your
regular development workflow much at all.

`./docker/dev.sh` can be used to stop, rebuild, and restart the dev container
in a known "reset" state.  When anything in `docker/` changes, you'll have to
run this.

If you suspect some of your containers are out of sync, you can use
`./docker/clean.sh` to stop, remove, and rebuild them.  This doesn't affect
your images, just your containers, so it's usually under one minute.

Common ONI Docker commands
---

Make sure you're familiar with our common list of commands, detailed in our
[[Docker Examples]] page.
