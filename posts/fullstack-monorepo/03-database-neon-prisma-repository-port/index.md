---
title: "A database behind a repository port: Neon and Prisma in a NestJS monorepo"
subtitle: "Add Postgres to the API with Prisma and migrations, and keep the ORM in one folder so the rest of the code can be tested without it."
seoTitle: "Neon Postgres & Prisma 7 behind a repository port in NestJS"
slug: "a-database-behind-a-repository-port-neon-and-prisma-in-a-nestjs-monorepo"
series: "fullstack-monorepo"
seriesPart: 3
templateTag: "v0.3.0"
tags: ["typescript", "nestjs", "prisma", "postgres", "neon", "monorepo"]
cover: "assets/cover.png"
status: needs-sync
hashnodeUrl: "https://sonaliparekh.hashnode.dev/a-database-behind-a-repository-port-neon-and-prisma-in-a-nestjs-monorepo"
publishedAt: "2026-12-08"
---

## In short

- The API from part 2 now stores data. We add a `notes` resource, backed by Postgres on [Neon](https://neon.com) through Prisma 7, with committed SQL migrations.
- The service layer depends on a `NotesRepository` port that we own. Prisma lives in one folder, and a lint rule keeps it there. Tests use an in-memory fake.
- One contract test runs against both the fake and the real database, so the two cannot drift apart.
- The post lists the errors we hit, including three that cost time: a pnpm install-script block, a lint pattern that matched our own folder, and a green test run that had silently skipped the database half.
- The code for this post is tagged [`v0.3.0`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.3.0).

## How this series works

This is part 3 of a series on building a fullstack TypeScript monorepo in your own repo, layer by layer. A public template repo holds the finished result of each part, and each part ends at a git tag, so you can check out the exact state a post describes. [Part 1](https://sonaliparekh.hashnode.dev/typescript-monorepo-pnpm-turborepo-nestjs) built the monorepo and the API. [Part 2](https://sonaliparekh.hashnode.dev/expo-nextjs-shared-ui-package-tamagui) added the Next.js and Expo apps.

The seam rule from part 1 continues: a library that carries behaviour sits behind a module we own, one adapter folder imports it, and a lint rule enforces it ([ADR-0004](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.3.0/docs/adr/0004-third-party-libraries-sit-behind-a-seam.md)). Tamagui was the first library to follow it. Prisma is the second.

## What you will have at the end

The API from part 2 now stores data. A `notes` resource sits on Postgres on [Neon](https://neon.com) through Prisma 7, behind a repository port, and the notes survive a restart. A blank title gets a `400`. A committed migration creates the `notes` table.

Here is the finished state. Clone the tag, point it at a Postgres database, create the table and start the API. A free Neon project or any local Postgres works, and the Neon steps are further down:

```bash
git clone --branch v0.3.0 https://github.com/sonalip9/fullstack-monorepo-template.git
cd fullstack-monorepo-template
pnpm install
cp apps/api/.env.example apps/api/.env   # then set DATABASE_URL to your database
pnpm --filter @template/api db:deploy
pnpm dev
```

In a second terminal:

```bash
curl -X POST localhost:3000/notes -H 'content-type: application/json' -d '{"title":"hello"}'
# {"id":"6ead205e-6c06-4f1d-9a9a-3b2d6989ccaa","title":"hello","createdAt":"2026-12-03T11:44:24.071Z"}
curl localhost:3000/notes
# [{"id":"6ead205e-...","title":"hello","createdAt":"2026-12-03T11:44:24.071Z"}]
```

To run what CI runs before you push, use `pnpm check`. With `DATABASE_URL` set, it also runs the Prisma half of the contract test. This is the shape of the code:

<!-- Hashnode: upload assets/code-shape-part-3.png in the editor; it gives you a CDN URL to use instead of the relative path below. -->
![The notes code after part 3: NotesController calls NotesService, which depends on the NotesRepository port. InMemoryNotesRepository (used in tests) and PrismaNotesRepository (in src/database/prisma, talking to Postgres on Neon) both implement the port. packages/types supplies Note and CreateNoteInput to the controller and the port.](assets/code-shape-part-3.png)

## What you need

Everything from parts 1 and 2, plus a Postgres database. Either a free Neon project or any local Postgres works. The versions below are what the lockfile holds at `v0.3.0`:

| Tool | Version |
| --- | --- |
| Node.js | 24.15.0 or newer |
| pnpm | 12.14.0 |
| Prisma (`prisma`, `@prisma/client`, `@prisma/adapter-pg`) | 7.10.1 |
| Postgres in CI | 17 (service container) |

On 3 December 2026 Neon's Free plan listed 100 projects with 10 branches each, 100 CU-hours of compute per project per month and 1 GB of storage per project. Compute scales to zero after 5 minutes of inactivity and that cannot be turned off ([Neon: Free plan limits](https://neon.com/faqs/free-plan-limits-and-quotas)). For a hobby API that is enough. The cost is a slower first request after a pause.

### Options for the database host

| Option | Pick it when | Notes |
| --- | --- | --- |
| Neon (used here) | You want free, hosted Postgres with branches you can create per environment. | Scale to zero on the Free plan. A branch is a copy-on-write clone of its parent ([docs](https://neon.com/docs/introduction/branching)). |
| Supabase | You also want auth, storage and a generated API. | More than this template needs, so more to keep up. |
| Railway | You like its deploy flow. | A Free plan with $5 of usage a month and no card, where idle services sleep; its pricing page shows no date ([Railway: plans](https://docs.railway.com/reference/pricing/plans)). |
| AWS RDS | You already live in AWS. | Costs while idle and needs networking set up. |
| Local Docker Postgres | You only need development. | Free and fast, but gives no hosted environment for later parts. |

### Options for the ORM

| Option | Pick it when | Notes |
| --- | --- | --- |
| Prisma 7 (used here) | You want a schema file, generated types and a built-in migration workflow. | Needs a driver adapter and a generate step. |
| Drizzle | You prefer schema written in TypeScript and SQL-like queries. | Migrations through `drizzle-kit`. |
| TypeORM | Your team already uses decorator entities with Nest. | Weaker query typing. |
| Kysely | You want a typed query builder and your own migration tool. | Not an ORM. |

## Step 1: Write the domain before the database

The order matters here. We start with the part that has rules, and we write the tests first. The types go in `packages/types`, so the API and both frontends can share them:

```ts
export interface Note {
  id: string;
  title: string;
  /** ISO 8601 timestamp of when the note was created. */
  createdAt: string;
}

export interface CreateNoteInput {
  title: string;
}
```

The port is an abstract class. A class works as a Nest injection token, and an interface does not exist at runtime:

```ts
export abstract class NotesRepository {
  abstract create(input: CreateNoteInput): Promise<Note>;
  /** Newest note first. */
  abstract list(): Promise<Note[]>;
}
```

The service holds the rules: a title is trimmed, must not be empty and may be at most 120 characters. This is one of the tests, written before the service existed:

```ts
it('rejects a title that is too long', async () => {
  const service = setup();

  await expect(service.create({ title: 'x'.repeat(MAX_TITLE_LENGTH + 1) })).rejects.toBeInstanceOf(
    InvalidNoteError,
  );
  await expect(service.create({ title: 'x'.repeat(MAX_TITLE_LENGTH) })).resolves.toBeDefined();
});
```

`setup()` builds the service with `InMemoryNotesRepository`, a fake that keeps notes in an array. No database is involved, so these tests run in milliseconds.

**Gotcha: a synchronous throw.** Our first version of `create` was not `async`, so on bad input it threw instead of returning a rejected promise. The test `rejects.toBeInstanceOf(...)` failed with the error itself. Marking the method `async` fixes it, and it is the right contract anyway: callers of an async method expect to handle failure through the promise.

Run the tests with `pnpm --filter @template/api test`.

## Step 2: Add Prisma

Install the three packages at the same exact version:

```bash
pnpm --filter @template/api add --save-exact @prisma/client@7.10.1 @prisma/adapter-pg@7.10.1
pnpm --filter @template/api add --save-exact -D prisma@7.10.1
```

**Gotcha: the pinned version.** On 3 December 2026 the npm `latest` tag of the `prisma` CLI pointed at a release candidate, `8.0.0-rc.39`, while `@prisma/client` and the adapters were still on `7.10.1`. We pinned all three to `7.10.1`. A template should not ship a release candidate, and the three packages have to match.

**Gotcha: `ERR_PNPM_IGNORED_BUILDS`.** The second command fails with this error:

```text
Error: ERR_PNPM_IGNORED_BUILDS
Ignored build scripts: @prisma/engines@7.10.1, prisma@7.10.1
```

Since part 1 the template denies every install script in `pnpm-workspace.yaml` until a package proves it needs one. The Prisma postinstall script only pre-downloads engine binaries, and the CLI fetches what it needs on first use, so we keep the scripts denied and say why:

```yaml
allowBuilds:
  '@swc/core': false
  # Postinstall pre-downloads engine binaries. `prisma migrate` fetches the one
  # it needs on first use, so the script is not needed.
  '@prisma/engines': false
  prisma: false
```

`pnpm approve-builds` would have made the error go away. It would also have run code from the package on every install. We ran `prisma migrate dev` afterwards to check, and it worked.

### The schema and the config

Prisma 7 changed three things you will meet in older guides. The generator is `prisma-client` and needs an `output` folder. The connection URL for the CLI moved out of the schema into `prisma.config.ts`. And the client needs a driver adapter at runtime. This is [`schema.prisma`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.3.0/apps/api/prisma/schema.prisma):

```prisma
generator client {
  provider = "prisma-client"
  output   = "../src/database/prisma/generated"
}

datasource db {
  provider = "postgresql"
}

model Note {
  id        String   @id @default(uuid()) @db.Uuid
  title     String   @db.VarChar(120)
  createdAt DateTime @default(now()) @map("created_at") @db.Timestamptz(3)

  @@map("notes")
}
```

And [`prisma.config.ts`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.3.0/apps/api/prisma.config.ts):

```ts
import { existsSync } from 'node:fs';
import { defineConfig } from 'prisma/config';

if (existsSync('.env')) process.loadEnvFile('.env');

export default defineConfig({
  schema: 'prisma/schema.prisma',
  migrations: { path: 'prisma/migrations' },
  datasource: {
    // Migrations need a direct connection. With a pooled DATABASE_URL, set DIRECT_URL too.
    url: process.env['DIRECT_URL'] ?? process.env['DATABASE_URL'] ?? '',
  },
});
```

`process.loadEnvFile` is built into Node, so there is no `dotenv` dependency. The app does the same in a three-line `loadEnv()` helper. Real environment variables win over the file.

### Two connection strings

Neon offers a pooled and a direct connection string for the same database. The pooled host name ends in `-pooler`. Neon's advice is to use a direct connection for schema migrations ([Neon: connection pooling](https://neon.com/docs/connect/connection-pooling)). So the app reads `DATABASE_URL`, and the Prisma CLI reads `DIRECT_URL` first and falls back to `DATABASE_URL`. On a local Postgres you set only the first one. In a test on a free Neon project, `migrate deploy` also worked with only the pooled string set, so the fallback does no harm for a first try. Keep `DIRECT_URL` anyway: the Neon advice above is the one to follow for migrations that hold locks.

### The first migration

Create a local database and copy the example env file:

```bash
cp apps/api/.env.example apps/api/.env   # set DATABASE_URL
pnpm --filter @template/api db:migrate
```

Prisma writes the SQL and applies it. We commit the file, so every environment gets the same table:

```sql
-- CreateTable
CREATE TABLE "notes" (
    "id" UUID NOT NULL,
    "title" VARCHAR(120) NOT NULL,
    "created_at" TIMESTAMPTZ(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT "notes_pkey" PRIMARY KEY ("id")
);
```

`db:migrate` runs `prisma migrate dev`, which is for your own machine. Deploys and CI use `db:deploy`, which only applies committed migrations and never creates new ones.

### The generated client

The generated client is not committed. It goes in `src/database/prisma/generated`, which is git-ignored, and a Turborepo task generates it before anything that needs it:

```json
"db:generate": {
  "inputs": ["prisma/schema.prisma", "prisma.config.ts"],
  "outputs": ["src/database/prisma/generated/**"]
}
```

`build`, `lint`, `typecheck`, `test` and `dev` all list `db:generate` in `dependsOn`, so a fresh clone works with `pnpm install && pnpm check`.

## Step 3: The adapter, the seam and the lint rule

The adapter is the only file that maps database rows to the `Note` type. Its constructor takes a connection string, and no Prisma type appears in its public signature, so nothing outside the folder can see Prisma:

```ts
export class PrismaNotesRepository extends NotesRepository implements OnModuleDestroy {
  private readonly prisma: PrismaClient;

  constructor(connectionString: string) {
    super();
    this.prisma = new PrismaClient({ adapter: new PrismaPg({ connectionString }) });
  }

  async create(input: CreateNoteInput): Promise<Note> {
    const row = await this.prisma.note.create({ data: { title: input.title } });
    return toNote(row);
  }

  async list(): Promise<Note[]> {
    const rows = await this.prisma.note.findMany({ orderBy: { createdAt: 'desc' } });
    return rows.map(toNote);
  }

  async onModuleDestroy(): Promise<void> {
    await this.prisma.$disconnect();
  }
}
```

One module picks the adapter. If you change the database library, this file and the adapter folder are what change:

```ts
@Module({
  providers: [
    {
      provide: NotesRepository,
      useFactory: () => {
        const url = process.env['DATABASE_URL'];
        if (!url) throw new Error('DATABASE_URL is not set. See apps/api/.env.example.');
        return new PrismaNotesRepository(url);
      },
    },
  ],
  exports: [NotesRepository],
})
export class DatabaseModule {}
```

The factory fails at startup with a readable message when the variable is missing, instead of on the first request.

### The lint rule

As in part 2, the seam holds only if a rule enforces it. ESLint blocks imports of `@prisma/*`, `prisma`, `pg` and the generated client outside the adapter folder. `prisma.config.ts` is the one other file that needs it:

```js
{
  rules: {
    'no-restricted-imports': [
      'error',
      {
        patterns: [
          {
            regex: '^(@prisma/.*|prisma|prisma/.*|pg)$|/generated/',
            message:
              'Depend on a repository port instead. Only src/database/prisma may import Prisma (ADR-0006).',
          },
        ],
      },
    ],
  },
},
{ files: ['src/database/prisma/**', 'prisma.config.ts'], rules: { 'no-restricted-imports': 'off' } },
```

We checked it by importing `PrismaClient` in a service. Lint fails with the message above.

**Gotcha: the pattern that matched our own folder.** Our first version used the `group` form with `'prisma/*'`. ESLint matches `group` patterns with gitignore rules, so `prisma/*` also matched `./prisma/prisma-notes.repository.js`, the import that `database.module.ts` needs. Lint failed on the files that were supposed to be allowed. A `regex` pattern anchored on the whole module name fixes it.

## Step 4: One contract, two adapters

A fake is only useful if it behaves like the real thing. So both adapters run the same test, in [`notes.repository.contract.ts`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.3.0/apps/api/test/notes.repository.contract.ts):

```ts
contract('in memory', () => new InMemoryNotesRepository());
contract('prisma', () => new PrismaNotesRepository(databaseUrl ?? ''), skipPrisma);
```

The Prisma half is skipped when `DATABASE_URL` is not set (and `CI` is not), so `pnpm test` works on a machine with no database. When it is set, the test checks that a created note has an id and an ISO timestamp, and that a list returns the newest note first. If you add a third adapter later, it has to pass the same two tests.

The e2e tests for `/health`, `/cors` and `/notes` replace the adapter with the fake, so they never need a database:

```ts
const moduleRef = await Test.createTestingModule({ imports: [AppModule] })
  .overrideProvider(NotesRepository)
  .useValue(new InMemoryNotesRepository())
  .compile();
```

**Gotcha: Turborepo hid the variable.** We first ran `DATABASE_URL=... pnpm test` and saw green. But the output said `4 tests | 2 skipped`: the Prisma half had not run. Turborepo's strict environment mode only passes variables a task declares, so the tests never saw `DATABASE_URL`. The fix is two lines in `turbo.json`. The `test` task declares the variable in `env`, which also makes it part of the cache key, and `dev` lists it in `passThroughEnv`:

```json
"test": { "env": ["DATABASE_URL"] },
"dev": { "passThroughEnv": ["PORT", "CORS_ORIGIN", "DATABASE_URL", "DIRECT_URL"] }
```

We also made the test stricter. When the `CI` variable is set, a missing `DATABASE_URL` fails the run instead of skipping half of the contract, so CI can never be green by accident:

```ts
const skipPrisma = !databaseUrl && !process.env['CI'];
contract('prisma', () => new PrismaNotesRepository(databaseUrl ?? ''), skipPrisma);
```

**A warning about the contract test.** It inserts rows. Point `DATABASE_URL` at a throwaway database when you run it, not at the one you develop against.

## Step 5: CI with a real database

CI needs two additions: a Postgres service container and a step that applies the migrations before the tests:

```yaml
env:
  DATABASE_URL: postgresql://postgres:postgres@localhost:5432/template_test
services:
  postgres:
    image: postgres:17
    env:
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: template_test
    ports:
      - 5432:5432
    options: >-
      --health-cmd "pg_isready -U postgres"
      --health-interval 5s
      --health-timeout 5s
      --health-retries 10
```

```yaml
- run: pnpm install --frozen-lockfile
- run: pnpm --filter @template/api db:deploy
- run: pnpm lint
```

Because CI runs `db:deploy`, a migration that does not apply cleanly to an empty database fails the pull request. The container is thrown away after each run, so the contract test can insert as many rows as it likes.

## Neon: one project, one branch per environment

The quickest route is the Neon CLI, because a command stays valid longer than a screenshot of a console. **Dashboard step:** first create a free Neon account in the browser at neon.com. Then install the CLI and sign in once. `neonctl auth` opens the browser:

```bash
npm install -g neonctl
neonctl auth
```

Then create the project. The CLI asks which organisation to use and offers to save it as your default. It writes that choice, an id and no secret, to a `.neon` file in the current directory. The template's `.gitignore` already lists that file. The command prints the project ID and a direct connection string:

```bash
neonctl projects create --name template --region-id aws-us-east-2
```

Copy the project ID from the output into a variable so the next commands stay short. Then write the two strings into `apps/api/.env`, apply the migration and add a `dev` branch:

```bash
export NEON_PROJECT_ID=<the ID printed above>

echo "DATABASE_URL=$(neonctl connection-string --project-id $NEON_PROJECT_ID --pooled)" >> apps/api/.env
echo "DIRECT_URL=$(neonctl connection-string --project-id $NEON_PROJECT_ID)" >> apps/api/.env

pnpm --filter @template/api db:deploy

neonctl branches create --name dev --project-id $NEON_PROJECT_ID
neonctl connection-string dev --project-id $NEON_PROJECT_ID --pooled
```

Skip the `cp apps/api/.env.example apps/api/.env` step from earlier if you use these commands, or the file ends up with two `DATABASE_URL` lines. The `--pooled` flag only adds `-pooler` to the host name ([neonctl: connection-string](https://github.com/neondatabase/neonctl)). The last command gives the `dev` branch's strings for local work. Production keeps the default branch.

A successful `db:deploy` prints the migration it applied:

```text
1 migration found in prisma/migrations

Applying migration `20261203114323_create_notes`

All migrations have been successfully applied.
```

If you prefer the console, open your project and click **Connect**. The "Connect to your branch" dialog has a **Connection pooling** switch. With it off you get the direct string, which is the one for `DIRECT_URL`. Switch it on and the host gains `-pooler`, which is the one for `DATABASE_URL`. **Show password** reveals the password, and **Copy snippet** copies the string. The dialog names the branch it shows, so open it on `dev` for that branch's strings.

A Neon branch is a copy-on-write clone, so you can try a risky migration on `dev` and delete the branch afterwards. The Free plan allows 10 branches per project. Part 6 creates a Neon project for each environment with Terraform instead of by hand.

## Swap it

Every choice here can change, and they differ in size.

| Layer | Used here | Alternatives | Effort to change |
| --- | --- | --- | --- |
| Database host | Neon | Supabase, Railway, RDS, local Postgres | Change two environment variables. It is plain Postgres. |
| ORM | Prisma 7 behind a port | Drizzle, TypeORM, Kysely | One adapter class (about 30 lines for one entity), the module factory, the schema and migration files, and the lint rule. About an hour or two. |
| Port style | Abstract class | Interface plus a string token | Minutes, but the token needs `@Inject` in every consumer. |

Because of the seam, swapping the ORM touches the adapter folder, `database.module.ts`, the Prisma config files, `package.json` and the lint rule. The service, the controller, the fake, the e2e tests, `packages/types` and every frontend stay as they are. The step-by-step notes are in [`docs/swapping/database.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.3.0/docs/swapping/database.md). The reasoning is in [ADR-0006](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.3.0/docs/adr/0006-database-neon-and-prisma-behind-a-repository-port.md).

## What I would do differently

First, I verified this against a local Postgres 16, and I have not yet run it against a Neon project or on GitHub Actions. The pooled and direct connection handling is where I expect the first surprise.

Second, a port with an abstract class and a fake is more structure than one table needs. For a throwaway app I would call Prisma from the service. I kept it because every later part adds tables, and this is the cheapest moment to set the pattern.

Third, the frontends do not show notes yet. I kept this part to the API on purpose, so the diff stays about the database. A notes screen belongs in a later part, once the apps have a shared client for more than one endpoint.

## Try it

```bash
git clone --branch v0.3.0 https://github.com/sonalip9/fullstack-monorepo-template.git
cd fullstack-monorepo-template
pnpm install
cp apps/api/.env.example apps/api/.env   # set DATABASE_URL
pnpm --filter @template/api db:deploy
pnpm dev
```

If you started your own project from the template, compare your repo against the tag with `git diff v0.2.0 v0.3.0`.

> **Starting your own project?** You can now create one from the latest version of the template:
>
> ```bash
> npm create @sonalip9/fullstack-monorepo@latest my-app
> ```
>
> The latest version may be ahead of this post. To follow along with the code exactly as described here, use the tagged `git clone` command for this post.

## What is next

The database URL now sits in a `.env` file, and the API needs it to start. In part 4 we move configuration into Doppler: one project, one config per environment, and `doppler run` for local development, so a secret never lives in a file you could commit.

## References

**Official documentation**

- Prisma: [Prisma ORM 7 upgrade guide](https://www.prisma.io/docs/guides/upgrade-prisma-orm/v7), [`prisma.config.ts`](https://www.prisma.io/docs/orm/reference/prisma-config-reference), [driver adapters](https://www.prisma.io/docs/orm/overview/databases/postgresql)
- Neon: [Free plan limits](https://neon.com/faqs/free-plan-limits-and-quotas), [connection pooling](https://neon.com/docs/connect/connection-pooling), [branching](https://neon.com/docs/introduction/branching)
- NestJS: [custom providers](https://docs.nestjs.com/fundamentals/custom-providers), [testing](https://docs.nestjs.com/fundamentals/testing)
- ESLint: [`no-restricted-imports`](https://eslint.org/docs/latest/rules/no-restricted-imports)
- Node.js: [`process.loadEnvFile`](https://nodejs.org/api/process.html#processloadenvfilepath)
- GitHub Actions: [PostgreSQL service containers](https://docs.github.com/en/actions/tutorials/use-containerized-services/create-postgresql-service-containers)

**Template files at `v0.3.0`**

- Port and service: [`apps/api/src/notes`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.3.0/apps/api/src/notes)
- Adapter: [`apps/api/src/database`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.3.0/apps/api/src/database)
- Schema and migrations: [`apps/api/prisma`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.3.0/apps/api/prisma)
- Contract test: [`apps/api/test/notes.repository.contract.ts`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.3.0/apps/api/test/notes.repository.contract.ts)
- Decisions: [ADR-0006](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.3.0/docs/adr/0006-database-neon-and-prisma-behind-a-repository-port.md), [`docs/swapping/database.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.3.0/docs/swapping/database.md)
