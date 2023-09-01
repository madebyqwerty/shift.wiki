# How to use locally?

## Requirements:
- [moonrepo](https://moonrepo.dev)
- [Docker compose](https://docker.com)
- Locally installed languages for the service you want to develop (refer to the service documentation page to see which you need)

## Run docker

You can start the local docker enviroment using the `docker compose up` command. If you have pulled new changes you should create a new version of the docker containers using the `docker compose up --build` command, to build the new versions.

When this command finishes, you can turn off the services which you want to develop. Use the Docker Desktop or [Docker extension](https://code.visualstudio.com/docs/containers/overview) for nice ui. And start the services you want to develop on locally using moon `moon run <service-name>:<development-command>`.

**Note:** by convention the `<development-command>` should be `dev`. But this does not apply to all services. Refer to their documentation to see how to use them.

## Debugging

- To create a new version without any cache you can use `docker compose build --no-cache`