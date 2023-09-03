# Postgres error relation "_name_" does not exist
This happens when the database schema isn't up to date or empty, to fix it run `moon run database:prisma/push`

***
# Uncaught error: Unknow response for startup N

Verify that the postgres database is up and running. If not you can start it using `docker compose up`

**Warning:** This will start all services, so turn off the ones you are using locally
***

# COPY failed: file not found in build context or excluded by .dockerignore: stat .moon/docker/workspace: file does not exist ERROR: Service 'web' failed to build : Build failed

`moon docker scaffold web`