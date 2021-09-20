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

You can use the [`nanosaur`](script_nanosaur) to start the nanosaur
```
nanosaur start
```
This command is equivalent of `docker-compose -f $NANOSAUR_DOCKER/docker-compose.yml up -d`, where `NANOSAUR_DOCKER` is **/opt/nanosaur**

## Stop nanosaur dockers

You can use the [`nanosaur`](script_nanosaur) to stop the nanosaur
```
nanosaur stop
```
This command is equivalent of `docker-compose -f $NANOSAUR_DOCKER/docker-compose.yml down`, where `NANOSAUR_DOCKER` is **/opt/nanosaur**