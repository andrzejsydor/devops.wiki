bind 'all interfaces' to 0.0.0.0

`docker run --rm -it -p 3000:3000 -v`

bind docker host's 127.0.0.1

`127.0.0.1:3000:3000`

docker build

`docker build --no-cache -t imageName .`

Shell Access

`docker exec -it my-container-name bash`

# Docker Compose

`docker-compose up -d`
-d detached

`docker-compose ps`

`docker-compose stop`


# MySQL

https://hub.docker.com/_/mysql/

## Create Database

`CREATE DATABASE db_name;`

`USE db_name;`

[Adminer](https://github.com/andrzejsydor/docker/wiki/Adminer)