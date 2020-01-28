**MARKED FOR DELETION PENDING v1.0 LAUNCH**

Common Docker Commands
---

These commands are listed roughly in order of what you're likely to need to use
first.  The list may not be comprehensive, but we hope it's a good start for
those new to docker and Open ONI.

### Rebuild dev containers

Builds or rebuilds the development setup.  Useful if you changed something
copied into the container, such as the various helper scripts in the `docker`
directory:

    docker-compose down
    docker-compose up

Or if you don't want to be "trapped" in the log output: `docker-compose up -d`

Remember, you can always get at logs via `docker-compose logs`, and drill down
just to the logs you want, which is usually the web service: `docker-compose logs web`.

### Load data

You will need to put NDNP-compliant newspaper batches in the `data/batches`
directory at the root of the project.  You can either wget a batch from
Chronicling America like below, or you can put some of our [short sample
batches](https://github.com/open-oni/sample-data) into the data directory.

Mirroring a batch from Chronicling America is easy, but can take a *lot* of time:

```bash
cd data
wget --recursive --no-host-directories --cut-dirs 1 --reject index.html* \
     --include-directories /data/batches/batch_uuml_thys_ver01/ \
     https://chroniclingamerica.loc.gov/data/batches/batch_uuml_thys_ver01/
cd ..

# You have to have the services running in order to ingest
docker-compose up -d
docker-compose exec web /load_batch.sh batch_uuml_thys_ver01
```

Then run our custom batch-loader wrapper:

    docker-compose exec web /load_batch.sh <batch_name>

`/load_batch.sh <batch_name>` is a shortcut for:

    manage load_batch /opt/openoni/data/batches/<batch_name>

And `manage` is a custom wrapper for the Django `manage.py` script, but it
fixes permissions so that any operations which alter the filesystem cache will
still be readable when the Apache user tries to read them.

### MySQL shell

    docker-compose exec rdbms mysql -uroot -p123456 -Dopenoni

### Purge a batch

    docker-compose exec web manage purge_batch batch_uuml_thys_ver01

### Run tests

    docker-compose -f test-compose.yml -p onitest up test

The test container definition runs a shortcut for unit tests with a special
settings file for forcing in reproducible URLs and ensuring a very "clean",
consistent environment.

### Rebuild static files

This is essential for theme development:

    docker-compose exec web manage collectstatic --noinput

### Jump into the container

    docker-compose exec web bash

### Jump into the Django shell

    docker-compose exec web manage shell

Work with the Django ORM like this:

    from core import models
    models.Titles.objects.all()

### Run arbitrary admin commands

`django-admin` is available within the container:

    docker-compose exec web django-admin help

Note that django-admin doesn't know about specific projects without passing the
--settings flag.  Instead, use `manage`, which is an alias to the `manage.py`
script within the Open ONI project:

    docker-compose exec web manage help batches

### Change dependencies

If requirements.pip is changed, you'll need to run the pip reinstall in the container:

    docker-compose exec web /pip-reinstall.sh

### Remove the containers (persistent data remains)

    docker-compose down

### Remove persistent data containers and data volumes

**NOTE**: Only do this if you want to restart with no data!

    docker-compose down
    docker volume rm open-oni_data-mariadb
    docker volume rm open-oni_data-solr

### Django Migrations in Docker

Roll back the database

    docker-compose exec web manage showmigrations
    docker-compose exec web manage migrate <app (core)> <migration name>

General Docker Reference
---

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

    docker-compose down
