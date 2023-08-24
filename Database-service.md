# Goal
This service is responsible for interacting with the database

# Info
- **Language:** Typescript/deno
- **Port:** 5000
- **Folder:** services/database

You need to have `prisma-kysely` installed as a global dependency. You can install it like this `npm i -g prisma-kysely`

***
# Tasks
## `start`
Starts the API server on localhost:5000

## `dev`
Starts the development server on localhost:5000

## `install`
caches all the dependencies inside the project

## `database`
- `database/push` - pushes the new schema changes to the database
- `database/generate` - Generates new kysely types using the `prisma-kysely` generator. See info on how to setup.

## `seed`
Adds user info into the database, for this to work you need to create `names.ts` file inside `src/utils` and export a list of names.
```ts
export const names = [
// All the names
]
```

# How to use logging

This service uses [optic](https://deno.land/x/optic@1.3.9) for it's logging needs.

To log you must first decide whic level described in the documentation of optic you want to use. Then you can use the `Meta` enum from `logger.ts` to add optional metadata, with the information of which part the log comes from.

You can find a nice example of logging in the `rabbitmq.ts` file.

```typescript
  async consumeFromQueue() {
    log.debug("Started onsuming from user_queue", Meta.rabbit);
    await this.channel.consume({ queue: this.queue.queue }, async () => {
      log.debug("Received request for all users", Meta.rabbit);
      const userQueue = await this.client.createQueue(
        this.channel,
        "user_queue"
      );

      log.debug("Fetching all users from database", Meta.db);
      const users = await getAllUsers();

      log.debug("Sending all users back to user_queue", Meta.rabbit);
      this.channel.publish(
        { routingKey: userQueue.queue },
        { contentType: "application/json" },
        new TextEncoder().encode(JSON.stringify(users))
      );
    });
  }
```







