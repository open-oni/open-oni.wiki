Run instructions for connecting to virtualbox:

    docker-machine ls

    docker-machine create --driver virtualbox oni
Where oni is the machine name

    docker-machine ls
to get the ip, eg: tcp://192.168.99.100:2376 

    eval "$(docker-machine env oni)"
Puts stuff in envoronment

Instructions from https://github.com/lyrasis/docker-chronam

    docker run -d    -p 3306:3306    --name mysql    -e MYSQL_ROOT_PASSWORD=123456    -e MYSQL_DATABASE=chronam    -e MYSQL_USER=chronam    -e MYSQL_PASSWORD=chronam    mysql

    mysql -h 192.168.99.100 -u root --password=123456
use the ip you retrieved above (without the port)
then run (in mysql):
    -e ALTER DATABASE chronam charset=utf8;

    export SOLR=4.10.4

Download/clone the repo at https://github.com/lyrasis/docker-chronam (for now) and cd to that directory, then run:

    docker run -d -p 8983:8983 --name solr -v /$(pwd)/solr/schema.xml:/opt/solr/example/solr/collection1/conf/schema.xml -v /$(pwd)/solr/solrconfig.xml:/opt/solr/example/solr/collection1/conf/solrconfig.xml makuk66/docker-solr:$SOLR

    docker run -i -t  -p 80:80 --name chronam  --link mysql:db  --link solr:solr -v /$(pwd)/data:/opt/chronam/data lyrasis/chronam:latest

## Stoping and Starting

    control c to stop  
    docker stop solr  
    docker stop mysql

doesn't work:  
    docker start mysql  
    docker start solr  
    docker start chronam

works:  
    docker start mysql  
    docker start solr  
possibly: docker rm chronam  
    docker run -i -t  -p 80:80 --name chronam  --link mysql:db  --link solr:solr -v /$(pwd)/data:/opt/chronam/data lyrasis/chronam:latest