# How to use locally?

## Requirements:
- [moonrepo](https://moonrepo.dev)
- [Docker](https://docker.com)
  - **Docker version:** >=24.0.0
  - **Docker compose:** >=2.0.0 (Warning use the version without the dash)
- Locally installed languages for the service you want to develop (refer to the service documentation page to see which you need)
- [Github CLI](https://github.com/cli/cli#installation) and authenticate to the CLI

## How to set-up

### 1. Pull the repository

```bash
gh repo clone madebyqwerty/shift
```

### 2. Scaffold the docker 

```bash
moon docker scaffold web
```
[more info here](https://moonrepo.dev/docs/commands/docker/scaffold)

### 3. Build the containers

```bash
docker compose build
```

**TIP:** Use the `--no-cache` flag to build everything from scratch.

### 4. Run docker

```bash
docker compose up
```

This will start all the containers needed for the application.

### 5. Seed the database

1. Add a `names.ts` with names to save to the database
2. Update the schema of the database
```bash
moon run database:prisma/push
```
3. Seed the database
```bash
moon run database:seed
``` 
You need to run this commands with the docker containers open

### 6. Develop your own service

When this command finishes, you can turn off the services which you want to develop. Use the Docker Desktop or [Docker extension](https://code.visualstudio.com/docs/containers/overview) for nice ui. And start the services you want to develop on locally using moon `moon run <service-name>:<development-command>`.

**Note:** by convention the `<development-command>` should be `dev`. But this does not apply to all services. Refer to their documentation to see how to use them.

## Debugging

- To create a new version without any cache you can use `docker compose build --no-cache`