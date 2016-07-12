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

For Linux users who can't (or don't want to) expose port 80, the environment
variable `DOCKERPORT` will override the default of using port 80.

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

### Change dependencies

If requirements.pip is changed, you'll need to run the pip install in the container:

```bash
docker exec -it openoni-dev /pip-install.sh
```

### Load data

Since you are using docker, you will put data in `docker/data` rather than the
`data` directory at the root of the project.  You can either wget a batch from
Chronicling America like below, or you can put some of our [short sample
batches](https://github.com/open-oni/sample-data) into the data directory.

```bash
cd docker/data
wget --recursive --no-host-directories --cut-dirs 1 --reject index.html* \
     --include-directories /data/batches/batch_uuml_thys_ver01/ \
     http://chroniclingamerica.loc.gov/data/batches/batch_uuml_thys_ver01/
cd ../..
docker exec -it openoni-dev /load_batch.sh batch_uuml_thys_ver01
```

### Purge a batch

```
docker exec -it openoni-dev /purge_batch.sh batch_uuml_thys_ver01
```

### Run tests

```bash
docker exec -it openoni-dev /test.sh
```

### Jump into the container

```bash
docker exec -it openoni-dev bash
```

### Run an arbitrary django-admin command

`docker exec -it openoni-dev /django_admin help batches`

### Remove the containers (not persistent data)

```bash
./docker-clean.sh
```

### Remove persistent data containers and data volumes

**NOTE**: Only do this if you want to restart with no data!

```bash
docker rm openoni-dev-data-mysql openoni-dev-data-solr
docker volume rm $(docker volume ls -qf dangling=true)
```

General Docker Reference
---

### Machines (OS X & Windows VMs)

    docker-machine ls

### Images

    docker images             # list images
    docker rm image_name      # delete an image (need to remove containers, first)

### Containers

    docker ps -a              # all containers, including stopped
    docker ps                 # all running containers
    docker rm container_id    # remove container (if stopped)
    docker rm container_name  # remove container (if stopped)

### Data Volumes

    docker volume ls                   # list all data volumes
    docker volume ls -f dangling=true  # list data volumes not associated with a container
    docker volume rm volume_name       # delete data volume

### Stop containers and Docker VM

    docker stop openoni-dev-solr openoni-dev-mysql openoni-dev
    docker-machine stop default
