Follow the instructions on [nanosaur.ai install](https://nanosaur.ai/install/#install-and-run-nanosaur)

# Installer

The script installs on the NVIDIA Jetson

* nanosaur bash command
* jetson-stats
* docker-compose
* Dump docker-compose and pull all images
* Run as a daemon the nanosaur docker-compose

# Works with Nanosaur containers

Nanosaur is made on docker, and all scripts are running directly there.

## Start nanosaur dockers

Go on your home and start all containers
```
cd $HOME
docker-compose up -d
```

## Stop nanosaur dockers

To stop is simple, write the command below
```
cd $HOME
docker-compose down
```