# Goal
This service is responsible for interacting with the database

# Info
- **Language:** Typescript/deno
- **Port:** 5000
- **Folder:** services/database

***
# Tasks
## `start`
Starts the API server on localhost:5000

## `dev`
Starts the development server on localhost:5000

## `install`
caches all the dependencies inside the project

## `generate`
Generates openapi client inside `packages/database-service-client`

## `serve-api`
will start the swagger ui 

## `database`
- `database/push` - pushes the new schema changes to the database

## `seed`
Adds user info into the database, for this to work you need to create `names.ts` file inside `src/utils` and export a list of names.
```ts
export const names = [
// All the names
]
```
