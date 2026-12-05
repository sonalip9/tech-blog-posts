---
title: "Secrets without a .env file: Doppler and a typed config in a NestJS monorepo"
subtitle: "Keep secrets out of files you could commit, run the API with doppler run, and make the app fail at startup with a message that names the missing variable."
seoTitle: "Doppler secrets and a typed environment config for NestJS"
slug: "doppler-secrets-typed-config-nestjs"
series: "fullstack-monorepo"
seriesPart: 4
templateTag: "v0.4.0"
tags: ["typescript", "nestjs", "doppler", "secrets", "devops", "monorepo"]
cover: "assets/cover.png"
status: draft
hashnodeUrl: ""
publishedAt: ""
---

<!-- DRAFT NOTES (delete before publishing)
- The Doppler CLI could not be installed where this draft was written, so `doppler login`, `doppler setup` and `doppler run` were NOT run. The same environment-injection path was checked with plain environment variables (see "Check it without Doppler"). Run every TODO(verify) step with a real free Doppler account first.
- Doppler plan limits were read on 2026-12-03 from doppler.com/pricing (no date on the page). Re-check before publishing.
- Config slugs dev, stg, prd are assumed. Doppler's docs confirm the three default environments and a token example with `prd`, but not the other two slugs.
-->

## In short

- Part 3 left `DATABASE_URL` in a `.env` file. We move it into [Doppler](https://www.doppler.com), so local development starts with `doppler run -- pnpm dev` and no secret is written to disk.
- The API never imports Doppler. It reads environment variables through one function, `loadConfig`, which checks them at startup and names every missing or invalid variable in one error, without printing a value.
- A Turborepo setting from part 3 turns out to matter more now: strict environment mode hides variables from tasks.
- The code for this post is tagged [`v0.4.0`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.4.0).

## How this series works

This is part 4 of a series on building a fullstack TypeScript monorepo in your own repo, layer by layer. A public template repo holds the finished result of each part, and each part ends at a git tag. [Part 1](https://sonaliparekh.hashnode.dev/typescript-monorepo-pnpm-turborepo-nestjs) built the monorepo and the API, [part 2](https://sonaliparekh.hashnode.dev/expo-nextjs-shared-ui-package-tamagui) added two frontends, and part 3 added the database.

The seam rule says a library that carries behaviour sits behind a module we own. This part is the first one where the rule needs no adapter folder, and the post explains why.

## What you will have at the end

```bash
doppler login
pnpm secrets:setup   # reads doppler.yaml
pnpm dev:secrets     # doppler run -- pnpm dev
```

The API starts with `DATABASE_URL` from Doppler. Without it, the API refuses to start and says why:

```text
ConfigError: Invalid environment: DATABASE_URL is not set. See apps/api/.env.example or run through Doppler.
```

<!-- Hashnode: upload assets/config-flow-part-4.png in the editor; it gives you a CDN URL to use instead of the relative path below. -->
![How a secret reaches the app: Doppler (project template, configs dev, stg and prd) injects secrets into the process environment through doppler run, with a .env file as fallback. loadConfig(env) is the one place that reads the environment and returns an AppConfig with databaseUrl, port and corsOrigin, which the NestJS modules use.](assets/config-flow-part-4.png)

## What you need

Everything from the earlier parts, plus a free Doppler account and the Doppler CLI.

| Tool | Version or plan |
| --- | --- |
| Doppler CLI | current release, from [the install page](https://docs.doppler.com/docs/cli) |
| Doppler plan | Developer: free for 3 users, 10 projects, 4 environments per project, 50 service tokens ([pricing page](https://www.doppler.com/pricing), read on 3 December 2026) |
| Everything else | unchanged since `v0.3.0` |

Install the CLI with `brew install dopplerhq/cli/doppler` on macOS, `winget install doppler.doppler` on Windows, or the install script on Linux. The [CLI page](https://docs.doppler.com/docs/cli) has the exact commands.

### Options for secrets

| Option | Pick it when | Notes |
| --- | --- | --- |
| Doppler (used here) | You want one place for local, CI and deployed secrets, hosted, with no server to run. | Free for 3 users. A CLI wraps your process: `doppler run -- <command>`. |
| Infisical | You want open source, or want to self-host later. | `infisical run` works the same way. Self-hosting is upkeep. |
| 1Password CLI | You already pay for 1Password. | `op run` with a file of `op://` references. |
| `.env` plus GitHub secrets | One developer, one environment. | Nothing to sign up for, but values drift between laptop, CI and host. |

## Step 1: Make the app read its environment in one place

We start in the code, before any tool, and with a test. The goal is one function that turns the environment into a typed object and fails clearly. This is one of the tests:

```ts
it('never puts a secret value in the error message', () => {
  try {
    loadConfig({ DATABASE_URL: 'mysql://user:hunter2@localhost/db' });
    expect.unreachable();
  } catch (error) {
    expect((error as ConfigError).message).not.toContain('hunter2');
  }
});
```

A connection string contains a password, so an error that echoes the value would put a secret into a log. The function checks the shape and reports only the variable's name. This is the core of [`app-config.ts`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.4.0/apps/api/src/config/app-config.ts):

```ts
export function loadConfig(env: Env): AppConfig {
  const problems: string[] = [];
  const read = (name: string): string | undefined => {
    const value = env[name];
    return value === undefined || value === '' ? undefined : value;
  };

  const databaseUrl = read('DATABASE_URL');
  if (databaseUrl === undefined) {
    problems.push('DATABASE_URL is not set');
  } else if (!/^postgres(ql)?:\/\//.test(databaseUrl)) {
    problems.push('DATABASE_URL must be a postgresql:// URL');
  }

  const rawPort = read('PORT');
  const port = rawPort === undefined ? DEFAULT_PORT : Number(rawPort);
  if (!Number.isInteger(port) || port < 1 || port > 65535) {
    problems.push('PORT must be a whole number from 1 to 65535');
  }

  if (problems.length > 0) {
    throw new ConfigError(
      `Invalid environment: ${problems.join('; ')}. See apps/api/.env.example or run through Doppler.`,
    );
  }
  // ...
}
```

Two details matter. All problems are collected and reported together, so you fix the environment once instead of once per restart. And an empty string counts as missing: tools that export an empty variable are a common source of confusing connection errors.

`AppConfig` is a small class with readonly fields. A class is also a Nest injection token, so a global `ConfigModule` provides it and the database module asks for it:

```ts
@Module({
  providers: [
    {
      provide: NotesRepository,
      inject: [AppConfig],
      useFactory: (config: AppConfig) => new PrismaNotesRepository(config.databaseUrl),
    },
  ],
  exports: [NotesRepository],
})
export class DatabaseModule {}
```

`main.ts` no longer touches `process.env` at all. It asks for the config and uses it:

```ts
const config = app.get(AppConfig);
enableCors(app, config.corsOrigin);
await app.listen(config.port);
```

### A test helper, because the rule of three arrived

Three e2e files now each built the testing module the same way, and each needed the config overridden as well as the repository. That is the third copy, so the setup moved into `test/test-app.ts`:

```ts
export async function createTestApp(): Promise<INestApplication> {
  const moduleRef = await Test.createTestingModule({ imports: [AppModule] })
    .overrideProvider(AppConfig)
    .useValue(testConfig)
    .overrideProvider(NotesRepository)
    .useValue(new InMemoryNotesRepository())
    .compile();
  return moduleRef.createNestApplication();
}
```

## Step 2: Set up Doppler

Part 3 left the two Neon connection strings in `apps/api/.env`. This step moves them into Doppler and then deletes that file, so you can see that the values now come from Doppler. Install the [Doppler CLI](https://docs.doppler.com/docs/install-cli) and sign in once:

```bash
doppler login
```

Create a project named `template` (use your own name and change it in `doppler.yaml`). A new project has three default environments, Development, Staging and Production ([Doppler: default environments](https://docs.doppler.com/docs/default-environments)). We use the configs `dev`, `stg` and `prd`.

```bash
doppler projects create template --description "Template app"
```

Next, fill `dev` straight from Neon. This reuses the `NEON_PROJECT_ID` variable from part 3 and never writes the strings to a file:

```bash
doppler secrets set --project template --config dev \
  "DATABASE_URL=$(neonctl connection-string --project-id $NEON_PROJECT_ID --pooled)" \
  "DIRECT_URL=$(neonctl connection-string --project-id $NEON_PROJECT_ID)"
```

The shell fills in the two strings before Doppler starts, so they appear briefly in the process list on your machine. On a shared machine, type them into the dashboard instead. Add `CORS_ORIGIN` only if it differs from the default, and add the same names to `stg` and `prd` with their own values when those environments exist (part 6).

A file in the repo tells the CLI which project and config to use, so nobody has to pick them by hand. This is [`doppler.yaml`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.4.0/doppler.yaml):

```yaml
setup:
  - project: template
    config: dev
```

`doppler setup --no-interactive` reads that file ([Doppler CLI: setup file](https://docs.doppler.com/docs/cli)). Two scripts in the root `package.json` wrap the commands, so the team types the same thing:

```json
"dev:secrets": "doppler run -- pnpm dev",
"secrets:setup": "doppler setup --no-interactive"
```

`doppler run -- <command>` starts the command with the config's secrets as environment variables. Nothing is written to disk, and when the process ends the values are gone.

Now remove the file from part 3 and start the API through Doppler:

```bash
rm apps/api/.env
pnpm secrets:setup
pnpm dev:secrets
```

The API starts and `curl localhost:3000/notes` answers, so the values came from Doppler. TODO(verify): run every command in this step with a real Doppler account, and confirm that a new project has the configs `dev`, `stg` and `prd`.

## Why there is no adapter folder this time

Parts 2 and 3 each ended with a folder, a lint rule and a swap note. Doppler needs none of the first two. The app imports no Doppler package. Doppler's whole interface to the code is the process environment, and `loadConfig` is the only reader of it. That is already a seam, and it is a stricter one than a lint rule, because there is nothing to import.

The swap note still exists ([`docs/swapping/secrets.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.4.0/docs/swapping/secrets.md)). Changing the tool means changing two scripts and one YAML file. The ADR says this out loud, so the missing lint rule reads as a decision, not an oversight ([ADR-0007](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.4.0/docs/adr/0007-secrets-in-doppler-and-a-typed-config.md)).

## Gotcha: Turborepo hides your secrets

Part 3's fix for the test task has a twin here. `doppler run -- pnpm dev` sets the variables for `pnpm`, which starts Turborepo, which starts the API. Turborepo's strict environment mode only passes variables that a task declares. If `DATABASE_URL` were missing from the task's `passThroughEnv`, the API would start without it and fail with the `ConfigError` above, even though Doppler had set it.

The `dev` task in `turbo.json` declares them:

```json
"dev": {
  "passThroughEnv": ["PORT", "CORS_ORIGIN", "DATABASE_URL", "DIRECT_URL"]
}
```

The rule for new variables: add them to `loadConfig`, to `.env.example` and to the `env` or `passThroughEnv` of every Turborepo task that needs them. `AGENTS.md` in the template says so.

## Check it without Doppler

Because the seam is the environment, you can test the whole path without a Doppler account. This is what we ran. With no `DATABASE_URL`, `pnpm dev` fails with the message above. With the variables set in the shell, the same command starts and `GET /notes` answers:

```bash
DATABASE_URL=postgresql://app:app@localhost:5432/template_dev PORT=3067 pnpm dev
curl localhost:3067/notes
```

`doppler run` does exactly that: it starts the command with the variables set. If this works and the Doppler version does not, the problem is in Doppler's setup, not in the app.

## Deployed environments: service tokens

On your laptop, `doppler login` gives the CLI your access. A deployed service should not use that. A Doppler service token gives read-only access to one config in one project ([Doppler: service tokens](https://docs.doppler.com/docs/service-tokens)). Doppler warns against using a CLI or personal token in live environments, because it carries the account's write access.

A token is passed as `DOPPLER_TOKEN`, and `doppler run -- <command>` then reads the config the token belongs to. This template does not use a token for Render: in part 6, Doppler's Render integration writes the secrets into the service. A token is what you would give a script or another host that needs read access to one config.

## Swap it

| Layer | Used here | Alternatives | Effort to change |
| --- | --- | --- | --- |
| Secrets manager | Doppler CLI | Infisical, 1Password CLI, `.env` plus GitHub secrets | Two scripts and one YAML file, plus moving the values. Minutes. |
| Config reading | `loadConfig` with a hand-written check | A schema library such as zod | Rewrite one file. Worth it once there are more than a handful of variables. |
| Fallback | `.env` loaded with `process.loadEnvFile` | Remove it, to make Doppler mandatory | Delete `loadEnv()` and its two callers. |

## What I would do differently

First, I could not run the Doppler CLI where I wrote this, so the commands come from Doppler's documentation and are marked in the draft. The environment path itself was run.

Second, the hand-written checks in `loadConfig` are fine for four variables. At ten I would use a schema library, and the function's signature would not change. I did not add a dependency for four `if` statements.

Third, a second `.env` fallback means two ways to start the API, and two ways is one more than I would like. I kept it so that someone without a Doppler account can still try the template. If you do not need that, delete it.

## Try it

```bash
git clone --branch v0.4.0 https://github.com/sonalip9/fullstack-monorepo-template.git
cd fullstack-monorepo-template
pnpm install
cp apps/api/.env.example apps/api/.env   # or set up Doppler
pnpm check
```

If you started your own project from the template, compare your repo against the tag with `git diff v0.3.0 v0.4.0`.

## What is next

So far everything runs on your machine. In parts 5 and 6 the infrastructure becomes code. Part 5 starts Terraform: a bootstrap layer, remote state in Cloudflare R2 and a reusable environment module. Part 6 uses it to create the Neon and Render resources for each environment, and part 7 deploys to them.

## References

**Official documentation**

- Doppler: [CLI](https://docs.doppler.com/docs/cli), [default environments](https://docs.doppler.com/docs/default-environments), [service tokens](https://docs.doppler.com/docs/service-tokens), [pricing](https://www.doppler.com/pricing)
- Turborepo: [environment variables](https://turborepo.dev/docs/crafting-your-repository/using-environment-variables)
- Node.js: [`process.loadEnvFile`](https://nodejs.org/api/process.html#processloadenvfilepath)
- NestJS: [custom providers](https://docs.nestjs.com/fundamentals/custom-providers)

**Template files at `v0.4.0`**

- Config: [`apps/api/src/config`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.4.0/apps/api/src/config)
- Test helper: [`apps/api/test/test-app.ts`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.4.0/apps/api/test/test-app.ts)
- Setup: [`doppler.yaml`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.4.0/doppler.yaml), [`turbo.json`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.4.0/turbo.json)
- Decisions: [ADR-0007](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.4.0/docs/adr/0007-secrets-in-doppler-and-a-typed-config.md), [`docs/swapping/secrets.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.4.0/docs/swapping/secrets.md)
