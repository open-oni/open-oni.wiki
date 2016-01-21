# Mac OS X Dev Installation Instructions

Open ONI uses docker for deployment.  This code can be found here:  [docker-open-oni](https://github.com/open-oni/docker-open-oni)

## Docker Installation

Head to the [docker toolbox](https://www.docker.com/docker-toolbox) and install it for Mac.  Follow the installation wizard.  You can use docker’s [walkthrough](https://docs.docker.com/mac/step_one/) if you have any questions about this step.

Docker will have installed two applications for you at the end of the process.  Open the Docker Quickstart Terminal and it will create a default virtual machine for docker to use.  This step may take some time.  It will look something like this:

    Creating Machine default...
    Creating CA: /Users/jdussault2/.docker/machine/certs/ca.pem
    Creating client certificate: /Users/jdussault2/.docker/machine/certs/cert.pem
    Running pre-create checks...
    Creating machine...
    (default) Copying /Users/jdussault2/.docker/machine/cache/boot2docker.iso to    
    /Users/jdussault2/.docker/machine/machines/default/boot2docker.iso...
    (default) Creating VirtualBox VM...
    (default) Creating SSH key...
    (default) Starting VM...
    [ some more stuff happens]
    To see how to connect Docker to this machine, run: /usr/local/bin/docker-machine env default

    Setting environment variables for machine default...
    
    
                            ##         .
                      ## ## ##        ==
                   ## ## ## ## ##    ===
               /"""""""""""""""""\___/ ===
          ~~~ {~~ ~~~~ ~~~ ~~~~ ~~~ ~ /  ===- ~~~
               \______ o           __/
                 \        \             __/
                  \____\_______/

    docker is configured to use the default machine with IP 192.168.99.100
    For help getting started, check out the docs at https://docs.docker.com

Verify that docker is installed correctly.

    docker run hello-world

You should get a big message that spits out “Hello from Docker” along with a bit more information.

## Docker Terminal Environment

Docker Quickstart Terminal opens a terminal and does this for you. If you manually open a Terminal and start trying to use docker commands, you will get an error about not being able to find the docker daemon. You will need to run this command:

    eval "$(docker-machine env default)"

Note:  If you are reinstalling docker-open-oni, you may want to remove existing images and containers.  See the bottom of this guide for more information.

## Getting the Open ONI Code

Let’s get started on open-oni, now.  First, you’ll need git installed in order to pull down the latest code.  If you don’t have git yet, there are a few options.

- GUI Application (like [Github Desktop](https://desktop.github.com/))
- git's website ([git](http://git-scm.com/download/mac))
- Homebrew package manager

If you’re not very comfortable installing things through the command line, I would recommend the first option.  If you’re moderately comfortable, then try the second option.  If you know what homebrew is then odds are you already have git.  :)

If you use a GUI, it will help you make an SSH key, which is used to secure your computer’s connection to Github.  If you opted not to use an application, then you’ll need to [make your own keys](https://help.github.com/articles/generating-ssh-keys/)

Pick a location on your computer where you would like to put the open oni project.  You’ll need to clone the open-oni docker project in this place, then cd into the new directory and clone open-oni INTO the docker repository from the docker terminal program.
That is to say, you’ll have a repository inside of a repository!
(If you are using the Github GUI application, clone one repo, and then clone the second setting the first as the location)

    git clone git@github.com:open-oni/docker-open-oni.git
    cd docker-open-oni
    git clone git@github.com:open-oni/open-oni.git

From the docker-open-oni directory run the dev.sh script.  This script builds an image and several containers and will probably take a while to run!

    ./dev.sh

While it's running, you'll see a lot of logging which will carry on for a while.  When it finally finishes, your terminal will look like it is hanging.  If you see this, then Open ONI is running!

    AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 172.17.0.4. Set the 'ServerName' directive globally to suppress this message


## Starting It Up!

In a new terminal window, get the docker environment set up:

    eval "$(docker-machine env default)"

Now you can interact with docker in this window.  Type `docker images` to see all the images that you'll need to run Open ONI:

    $ docker images

    REPOSITORY            TAG         IMAGE ID        CREATED                    VIRTUAL SIZE
    open-oni              dev         4082bb5847a2    About a minute ago         545.5 MB
    ubuntu                trusty      c4bea91afef3    44 hours ago               187.9 MB
    mysql                 latest      ea0aca21950d    2 weeks ago                360.3 MB
    makuk66/docker-solr   4.10.4      623684395e63    11 weeks ago               749.5 MB

Before you can view Open ONI in your browser, you'll have to find your virtual machine's IP.  Type `docker-machine ls` to view your machine:

    $ docker-machine ls

    NAME      ACTIVE   DRIVER         STATE     URL                                 DOCKER 
    default   -        virtualbox     Running   tcp://192.168.99.100:2376           v1.9.1

This will give you the address that you’ll go to in your browser to view open-oni.  In the above example, it lists `tcp://192.168.99.100:2376` as the address.  You will need to type `192.168.99.100` into your browser.  Leave off the tcp and the port (the final colon and four numbers at the end).

You should see the open-oni software in your browser!

Now it needs some data. In the terminal window you just opened to find the URL, change to the docker-open-oni directory.  We're going to download a batch.  If you already have a utility called `wget` installed, then you're ready to go and can skip the next instruction.  Otherwise, use Homebrew to install it.  [Install Homebrew](http://brew.sh/) via instructions on their site, then run:

    brew install wget

If you've got wget, download some data!  This will take a decent amount of time.  Like, the appropriate amount for making some tea.

    cd data   # docker-open-oni/data NOT docker-open-oni/open-oni/data
    wget --recursive --no-host-directories --cut-dirs 1 --reject index.html* --include-directories /data/batches/batch_uuml_thys_ver01/ http://chroniclingamerica.loc.gov/data/batches/batch_uuml_thys_ver01/
    cd ..

If you get a 503 error, their server may just be down for maintenance. Try the URL in browser for the full 503 error message and try again later.

In the above step, you downloaded a newspaper batch from the Library of Congress website.  You would be more than welcome to change the URL to look for your own batch(es), though this one is nice because it’s small.  You should only have to run this step once unless if you would like to add more batches.

You’re going to have to send commands to the open-oni-dev container that docker is running to tell open-oni to load the batch you just downloaded into mysql and solr.

    docker exec -it open-oni-dev /load_batch.sh batch_uuml_thys_ver01

Now you should be able to refresh the page in your browser and see one newspaper listed on the newspapers tab.  Congratulations!

## Shutting Down and Restarting Open ONI

Let’s shut it all down, now.  While everything is running, in your second terminal window you can type `docker ps` to view all the currently running containers

    $ docker ps

    CONTAINER ID     IMAGE                        COMMAND                   PORTS                    NAMES
    fcdc0da7163a     open-oni:dev                 "/startup.sh"             0.0.0.0:80->80/tcp       open-oni-dev
    18760cef0623     makuk66/docker-solr:4.10.4   "/bin/bash -c '/opt/s"    0.0.0.0:8983->8983/tcp   solr
    f8f660d04df2     mysql                        "/entrypoint.sh mysql"    0.0.0.0:3306->3306/tcp   mysql

If you press control + C in the terminal window that is running the open-oni-dev container and then run `docker ps` again, you’ll see the container is gone.  That is to say, it is stopped, but the container still exists.  You can see it if you run `docker ps -a`.

Stop all of the containers.

    docker stop solr
    docker stop mysql
    docker stop open-oni-dev

To work on open-oni again, you'll just need to start the containers up.  Be aware that if you rebuild your mysql and solr containers, the data we loaded into them earlier will be wiped and you’ll need to reload it (you can skip the step where you download it, however).  Just stopping the containers won’t wipe the data.

    docker start solr
    docker start mysql
    docker start open-oni-dev

You're done!  Now you can start working on Open ONI.

## Some Docker Reference

Images

    docker images           # list images
    docker rmi image_name   # delete an image (need to remove containers, first)

Containers

    docker ps -a              # all containers, including stopped
    docker ps                 # all running containers
    docker rm container_id    # remove container (if stopped)
    docker rm container_name  # remove container (if stopped)

If you need more options when working on Open ONI (like mounting additional volumes, etc), you can read up on more options here:  https://github.com/open-oni/docker-open-oni#open-oni-development

