# How to use locally?

## Requirements:
- [moonrepo](https://moonrepo.dev)
- [Docker compose](https://docker.com)
- Locally installed languages for the service you want to develop (refer to the service documentation page to see which you need)

## Run docker

You can start the local docker enviroment using the `docker compose up` command. If you have pulled new changes you should create a new version of the docker containers using the `docker compose up --build` command, to build the new versions.

## Debugging

- To create a new version without any cache you can use `docker compose build --no-cache`