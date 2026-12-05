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
- The API never imports Doppler. It reads environment variables through Nest's own `ConfigModule`, with the rules written as `class-validator` decorators. It checks them at startup and names every missing or invalid variable in one error, without printing a value.
- A Turborepo setting from part 3 turns out to matter more now: strict environment mode hides variables from tasks.
- The code for this post is tagged [`v0.4.0`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.4.0).

## How this series works

This is part 4 of a series on building a fullstack TypeScript monorepo in your own repo, layer by layer. A public template repo holds the finished result of each part, and each part ends at a git tag. [Part 1](https://sonaliparekh.hashnode.dev/typescript-monorepo-pnpm-turborepo-nestjs) built the monorepo and the API, [part 2](https://sonaliparekh.hashnode.dev/expo-nextjs-shared-ui-package-tamagui) added two frontends, and part 3 added the database.

The seam rule says a library that carries behaviour sits behind a module we own. This part is the first one where the rule needs no adapter folder, and the post explains why.

## What you will have at the end

Part 3 left `DATABASE_URL` in a `.env` file. Now the API reads its settings through Nest's `ConfigModule`, and the values come from Doppler, so no secret is written to disk. Without a valid `DATABASE_URL`, the API refuses to start and says why.

Here is the finished state. Clone the tag and run the checks:

```bash
git clone --branch v0.4.0 https://github.com/sonalip9/fullstack-monorepo-template.git
cd fullstack-monorepo-template
pnpm install
pnpm check
```

`pnpm check` runs what CI runs. Then start the API with no `DATABASE_URL` set and no `apps/api/.env` file, to see it fail clearly:

```bash
pnpm dev
```

```text
Error: Invalid environment: DATABASE_URL must be a URL address. See apps/api/.env.example or run through Doppler.
```

With the Doppler project from step 2, `pnpm dev:secrets` starts the API with the secrets injected. This is how a secret reaches the app:

<!-- Hashnode: upload assets/config-flow-part-4.png in the editor; it gives you a CDN URL to use instead of the relative path below. -->
![How a secret reaches the app: Doppler (project template, configs dev, stg and prd) injects secrets into the process environment through doppler run, with a .env file as fallback. Nest's ConfigModule is the one place that reads the environment. It validates it at startup and hands a typed ConfigService, with DATABASE_URL, PORT and CORS_ORIGIN, to the NestJS modules.](assets/config-flow-part-4.png)

## What you need

Everything from the earlier parts, plus a free Doppler account and the Doppler CLI.

| Tool | Version or plan |
| --- | --- |
| Doppler CLI | current release, from [the install page](https://docs.doppler.com/docs/cli) |
| Doppler plan | Developer: free for 3 users, 10 projects, 4 environments per project, 50 service tokens ([pricing page](https://www.doppler.com/pricing), read on 3 December 2026) |
| Everything else | unchanged since `v0.3.0` |

The install commands are in step 2.

### Options for secrets

| Option | Pick it when | Notes |
| --- | --- | --- |
| Doppler (used here) | You want one place for local, CI and deployed secrets, hosted, with no server to run. | Free for 3 users. A CLI wraps your process: `doppler run -- <command>`. |
| Infisical | You want open source, or want to self-host later. | `infisical run` works the same way. Self-hosting is upkeep. |
| 1Password CLI | You already pay for 1Password. | `op run` with a file of `op://` references. |
| `.env` plus GitHub secrets | One developer, one environment. | Nothing to sign up for, but values drift between laptop, CI and host. |

## Step 1: Let Nest read and check the environment

We start in the code, before any tool. Nest ships a configuration module, so the API does not need its own loader. Add it with the two packages its documentation uses for validation ([Nest: configuration](https://docs.nestjs.com/techniques/configuration)):

```bash
pnpm --filter @template/api add @nestjs/config class-validator class-transformer
```

The tests come first. This is one of them:

```ts
it('never puts a secret value in the error message', () => {
  expect(() =>
    validate({ DATABASE_URL: 'mysql://user:hunter2@localhost/db', PORT: 'hunter3' }),
  ).toThrow(expect.objectContaining({ message: expect.not.stringMatching(/hunter/) }));
});
```

A connection string contains a password, so an error that echoes the value would put a secret into a log. The rules are decorators on a class, not hand-written checks. This is the core of [`environment.ts`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.4.0/apps/api/src/config/environment.ts):

```ts
export class EnvironmentVariables {
  @IsUrl(postgresUrl)
  DATABASE_URL!: string;

  @IsOptional()
  @IsUrl(postgresUrl)
  DIRECT_URL?: string;

  @Type(() => Number)
  @IsInt()
  @Min(1)
  @Max(65535)
  PORT: number = DEFAULT_PORT;

  @IsString()
  @IsNotEmpty()
  CORS_ORIGIN: string = DEFAULT_CORS_ORIGIN;
}
```

Environment variables are always strings, so `@Type(() => Number)` turns `PORT` into a number before the checks run. A default is a plain property initializer. The only code we write is the small `validate` function that Nest's documentation shows. It builds the class from the environment, runs `class-validator` and throws one error with every message:

```ts
export function validate(config: Record<string, unknown>): EnvironmentVariables {
  const env = plainToInstance(EnvironmentVariables, config);
  const errors = validateSync(env, { stopAtFirstError: true });
  if (errors.length > 0) {
    const problems = errors.flatMap((error) => Object.values(error.constraints ?? {}));
    throw new Error(
      `Invalid environment: ${problems.join('; ')}. See apps/api/.env.example or run through Doppler.`,
    );
  }
  return env;
}
```

`class-validator`'s default messages name the variable, such as `DATABASE_URL must be a URL address`, and never include its value. `stopAtFirstError` keeps it to one message per variable, and all variables are reported together, so you fix the environment once instead of once per restart. An empty value, such as `PORT=`, is an error that names the variable.

`AppModule` registers Nest's `ConfigModule` with that function. The module also reads a `.env` file from the working directory when there is one, and real environment variables win over the file:

```ts
@Module({
  imports: [ConfigModule.forRoot({ isGlobal: true, validate }), NotesModule],
  controllers: [HealthController],
})
export class AppModule {}
```

Code that needs a value asks Nest's `ConfigService`. The second type argument says the values were validated, so `get` never returns `undefined`:

```ts
@Module({
  providers: [
    {
      provide: NotesRepository,
      inject: [ConfigService],
      useFactory: (config: ConfigService<EnvironmentVariables, true>) =>
        new PrismaNotesRepository(config.get('DATABASE_URL', { infer: true })),
    },
  ],
  exports: [NotesRepository],
})
export class DatabaseModule {}
```

`main.ts` no longer touches `process.env`. It asks for the same service:

```ts
const config = app.get<ConfigService<EnvironmentVariables, true>>(ConfigService);
enableCors(app, config.get('CORS_ORIGIN', { infer: true }));
await app.listen(config.get('PORT', { infer: true }));
```

### A test helper, and a catch

Three e2e files each built the testing module the same way, so the setup moved into `test/test-app.ts`, by the rule of three. There is one catch. `ConfigModule.forRoot` checks the environment when `AppModule` is imported, so a test needs `DATABASE_URL` set before that import. The helper sets a fake value if none exists, then imports the module:

```ts
process.env['DATABASE_URL'] ??= 'postgresql://test:test@localhost:5432/test';
const { AppModule } = await import('../src/app.module.js');

export async function createTestApp(): Promise<INestApplication> {
  const moduleRef = await Test.createTestingModule({ imports: [AppModule] })
    .overrideProvider(NotesRepository)
    .useValue(new InMemoryNotesRepository())
    .compile();
  return moduleRef.createNestApplication();
}
```

The value is never used to connect, because the repository is replaced by the in-memory fake. A real `DATABASE_URL`, if you have one, is left alone.

## Step 2: Set up Doppler

Part 3 left the two Neon connection strings in `apps/api/.env`. This step moves them into Doppler and then deletes that file, so you can see that the values now come from Doppler. Run every `pnpm` command in this post from the repository root. `secrets:setup` is a root script, so from `apps/api` pnpm answers `Command "secrets:setup" not found`.

First install the Doppler CLI ([install page](https://docs.doppler.com/docs/install-cli)). Pick the line for your system:

```bash
brew install dopplerhq/cli/doppler                      # macOS
scoop bucket add doppler https://github.com/DopplerHQ/scoop-doppler.git && scoop install doppler   # Windows
(curl -Ls --tlsv1.2 --proto "=https" --retry 3 https://cli.doppler.com/install.sh || wget -t 3 -qO- https://cli.doppler.com/install.sh) | sh   # Linux
doppler --version
```

Then sign in once. It opens a browser:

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

Parts 2 and 3 each ended with a folder, a lint rule and a swap note. Doppler needs none of the first two. The app imports no Doppler package. Doppler's whole interface to the code is the process environment, and Nest's `ConfigModule` is the only reader of it. That is already a seam, and it is a stricter one than a lint rule, because there is nothing to import.

The swap note still exists ([`docs/swapping/secrets.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.4.0/docs/swapping/secrets.md)). Changing the tool means changing two scripts and one YAML file. The ADR says this out loud, so the missing lint rule reads as a decision, not an oversight ([ADR-0007](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.4.0/docs/adr/0007-secrets-in-doppler-and-a-typed-config.md)).

## Gotcha: Turborepo hides your secrets

Part 3's fix for the test task has a twin here. `doppler run -- pnpm dev` sets the variables for `pnpm`, which starts Turborepo, which starts the API. Turborepo's strict environment mode only passes variables that a task declares. If `DATABASE_URL` were missing from the task's `passThroughEnv`, the API would start without it and fail with the error above, even though Doppler had set it.

The `dev` task in `turbo.json` declares them:

```json
"dev": {
  "passThroughEnv": ["PORT", "CORS_ORIGIN", "DATABASE_URL", "DIRECT_URL"]
}
```

The rule for new variables: add them to `EnvironmentVariables`, to `.env.example` and to the `env` or `passThroughEnv` of every Turborepo task that needs them. `AGENTS.md` in the template says so.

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
| Config reading | Nest `ConfigModule` with `class-validator` decorators | A Joi schema (Nest's docs show it too), or zod inside the same `validate` option | Rewrite one file, `environment.ts`. |
| Fallback | `.env` read by `ConfigModule` | Remove it, to make Doppler mandatory | Set `ignoreEnvFile: true` in `forRoot`. |

## What I would do differently

First, I could not run the Doppler CLI where I wrote this, so the commands come from Doppler's documentation and are marked in the draft. The environment path itself was run.

Second, my first version was a hand-written loader with its own error class and tests. That was about fifty lines that Nest's `ConfigModule` and `class-validator` already cover, so I deleted it. I should have looked at what the framework ships before writing a validator.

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
- NestJS: [configuration](https://docs.nestjs.com/techniques/configuration), [`class-validator`](https://github.com/typestack/class-validator)
- NestJS: [custom providers](https://docs.nestjs.com/fundamentals/custom-providers)

**Template files at `v0.4.0`**

- Config: [`apps/api/src/config`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.4.0/apps/api/src/config)
- Test helper: [`apps/api/test/test-app.ts`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.4.0/apps/api/test/test-app.ts)
- Setup: [`doppler.yaml`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.4.0/doppler.yaml), [`turbo.json`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.4.0/turbo.json)
- Decisions: [ADR-0007](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.4.0/docs/adr/0007-secrets-in-doppler-and-a-typed-config.md), [`docs/swapping/secrets.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.4.0/docs/swapping/secrets.md)
