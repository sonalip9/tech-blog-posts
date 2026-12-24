---
title: "Terraform for side projects, part 2: a Neon project per environment and a Render Blueprint"
subtitle: "Turn the environment module into real infrastructure, keep database passwords out of Terraform state, and describe the free Render services in a file Render applies itself."
seoTitle: "Terraform, Neon and a Render Blueprint for free environments"
slug: "terraform-for-side-projects-part-2-a-neon-project-per-environment-and-a-render-blueprint"
series: "fullstack-monorepo"
seriesPart: 6
templateTag: "v0.6.0"
tags: ["terraform", "neon", "render", "infrastructure-as-code", "postgres", "monorepo"]
cover: "assets/cover.png"
status: needs-sync
hashnodeUrl: "https://sonaliparekh.hashnode.dev/terraform-for-side-projects-part-2-a-neon-project-per-environment-and-a-render-blueprint"
publishedAt: "2026-12-08"
---

## In short

- Part 5 built an `environment` module that only named things. Now it creates a Neon project per environment.
- Database passwords never pass through Terraform. The official Neon provider hands out connection strings as ephemeral values that are not stored in state, so one `neonctl` command per URL copies them from Neon straight into Doppler.
- Render is not in Terraform. The two API services, staging and production, are described in a `render.yaml` Blueprint on the free plan, and Render applies it. The free plan skips Render's pre-deploy command, so migrations run in the start command.
- Everything is a command except a few dashboard steps, each marked in the post: creating API keys, and connecting Doppler to Render, which has no CLI or API. The services come from `render ea blueprints create`.
- This part changes two things in the series plan: Terraform does not manage Doppler, and Render is a Blueprint. The post explains why.
- The code for this post is tagged [`v0.6.0`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.6.0).

## How this series works

This is part 6 of a series on building a fullstack TypeScript monorepo in your own repo, layer by layer. A public template repo holds the finished result of each part, and each part ends at a git tag. Part 5 set up Terraform with remote state on Cloudflare R2 and an `environment` module with tests. Part 7 adds CI/CD and releases on top of what we create here.

## What you will have at the end

One `terraform apply` per environment creates its database project. One Blueprint creates the API services:

| Environment | Neon project | Render service | Deploys |
| --- | --- | --- | --- |
| `dev` | `template-dev` | none, run the API locally | |
| `stg` | `template-stg` | `template-stg-api`, free plan | by Render, after the CI checks pass (part 7) |
| `prd` | `template-prd` | `template-prd-api`, free plan | from GitHub Actions, on request (part 7) |

Here is the finished state, as far as you can check it without cloud accounts. Clone the tag and run the module's tests, which use a mocked provider:

```bash
git clone --branch v0.6.0 https://github.com/sonalip9/fullstack-monorepo-template.git
cd fullstack-monorepo-template/infra/modules/environment
terraform init -backend=false
terraform test
```

An apply is a different matter. It creates a real Neon project, so this post does not ask you to run one. To run what CI runs for the TypeScript code, use `pnpm check` from the repo root. This is what the stg setup looks like:

<!-- Hashnode: upload assets/stg-environment-part-6.png in the editor; it gives you a CDN URL to use instead of the relative path below. -->
![The stg setup: terraform apply in envs/stg creates a Neon project (template-stg), and the Render Blueprint, render.yaml, creates a Render web service (template-stg-api). A neonctl command copies the connection URLs from Neon into the Doppler stg config, Doppler syncs them to Render through its integration, and Render runs db:deploy against Neon every time the service starts.](assets/stg-environment-part-6.png)

## What you need

| Tool | Version or plan |
| --- | --- |
| Terraform | 1.10 or newer (ephemeral resources need 1.10); checked with 1.17.3 |
| Neon provider | `neondatabase/neon` 0.19.0-beta.4, pinned exactly |
| Neon | Free plan: 100 projects, 100 CU-hours per project per month, 1 GB storage per project ([plans](https://neon.com/docs/introduction/plans)) |
| Render | A free web service for each environment that deploys, with limits. See "The cost of the free plan" below. |
| Credentials | In Doppler with the Cloudflare ones from part 5: `NEON_API_KEY`, and for a Neon organization account `TF_VAR_NEON_ORG_ID`. A Render API key for the Doppler integration. |
| CLIs | `neonctl`, `doppler`, and the [Render CLI](https://render.com/docs/cli) |

### The steps that need a dashboard

Everything else in this part is a command. Four steps are not, and I mark each one **Dashboard step** where it comes up:

1. Create a Neon API key (Neon console, Account settings, API keys; for an organization, Organization settings).
2. Create a Render API key (Render, Account settings, API Keys), for Doppler.
3. Connect Doppler to Render (Doppler, Integrations, Render). Doppler has no CLI or API for this.
4. Once, [install the Render GitHub app](https://github.com/apps/render/installations/new) and include your repository under **Repository access**.

### Options for the API host

| Option | Pick it when | Notes |
| --- | --- | --- |
| Render (used here) | You want a Node service built from GitHub, a free tier and a config file in the repo. | Free services sleep after 15 minutes without traffic. |
| Fly.io | You are fine writing a Dockerfile. | Its [pricing page](https://fly.io/pricing?view=full) lists a Free plan with $5 of usage a month once you add a card, while its [docs](https://docs.fly.io/about/pricing/) say new organizations get only a short trial. Check the signup page before relying on either. |
| Railway | You like its deploy flow. | A Free plan gives $5 of usage a month with no card, and services sleep when idle ([Railway: plans](https://docs.railway.com/pricing/plans)). Always-on services need the $5 Hobby plan. |
| Google Cloud Run | You already have a Google Cloud project. | Scales to zero. Needs a container image. |

## Step 1: Neon, without passwords in state

The first resource is a Neon project, one per environment. Separate projects give each environment its own quota and keep one environment's mistake away from another. The Free plan allows 100 of them. This is the resource in [`main.tf`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.6.0/infra/modules/environment/main.tf):

```hcl
resource "neon_project" "this" {
  name      = local.name
  org_id    = var.neon_org_id
  region_id = var.neon_region

  branch = {
    name = "main"
  }
}
```

**Use the official provider.** The community provider `kislerdm/neon` was the one every older guide uses. Its repository was archived on 11 September 2026, and Neon now ships `neondatabase/neon` ([migration guide](https://neon.com/docs/reference/terraform-migrate)). It is still in beta, so we pin `0.19.0-beta.4` exactly. Check the registry for a stable release before you copy it. Guides written for the old provider use blocks (`branch { ... }`) where the new one uses attributes (`branch = { ... }`), and `"yes"` and `"no"` strings where the new one uses booleans.

**Where is the password?** Not in Terraform, on purpose. The old provider exposed `connection_uri` as a computed attribute, so the password ended up in state. The new one only gives out connection strings through an ephemeral resource, `neon_connection_uri`, and says it does not store passwords or connection strings in state ([Neon: Terraform](https://neon.com/docs/reference/terraform)).

That has a consequence worth understanding. Terraform does not let you pass an ephemeral value into an ordinary resource argument. So you cannot write the connection string into a Doppler secret from Terraform. The module exposes the two things it can: the project ID, which the next command needs, and the pooled host name, so you can check it:

```hcl
output "neon_project_id" {
  description = "ID of this environment's Neon project."
  value       = neon_project.this.id
}
```

After the apply, the Neon CLI reads the two connection strings and pipes them into Doppler, as `DATABASE_URL` (pooled) and `DIRECT_URL`, in the config for that environment. This is the same pair of variables from part 3. The password goes from Neon to Doppler without touching a file, your terminal or a state bucket. Keep `--silent`: without it, `doppler secrets set` prints what it saved, password included.

```bash
ID=$(doppler run -- terraform output -raw neon_project_id)
doppler run -- neonctl connection-string --project-id "$ID" --pooled | tr -d '\n' | doppler secrets set --silent DATABASE_URL --project template --config stg
doppler run -- neonctl connection-string --project-id "$ID" | tr -d '\n' | doppler secrets set --silent DIRECT_URL --project template --config stg
```

Check the two hosts without printing a password. The first must contain `-pooler` and the second must not:

```bash
for k in DATABASE_URL DIRECT_URL; do doppler secrets get $k --project template --config stg --plain | sed -E 's#.*@([^/]+)/.*#\1#'; done
```

`neonctl` runs through `doppler run` because `NEON_API_KEY` lives in the infrastructure Doppler project from part 5.

**Dashboard step:** create that key in the Neon console first, and store it with `doppler secrets set --silent NEON_API_KEY --project template-infra --config dev`.

**An organization account needs one more value.** My first apply failed with `org_id is required`. The environment folders take it from a variable named in capitals, because Doppler only accepts uppercase secret names and Terraform reads `TF_VAR_<name>` exactly. List your organizations with `doppler run -- neonctl orgs list`, then store the ID with `doppler secrets set --silent TF_VAR_NEON_ORG_ID --project template-infra --config dev`. On a personal account, leave it unset.

I ran the apply and both `neonctl` lines against a real Neon project, and they worked, including `host_pooler`.

## Step 2: Render, with a Blueprint instead of Terraform

The API services live in [`render.yaml`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.6.0/render.yaml), a Render [Blueprint](https://render.com/docs/infrastructure-as-code). Here is one of the two services, trimmed:

```yaml
services:
  - type: web
    name: template-stg-api
    runtime: node
    plan: free
    region: ohio
    buildCommand: corepack enable && pnpm install --frozen-lockfile && pnpm turbo run build --filter=@template/api
    startCommand: pnpm --filter @template/api db:deploy && node apps/api/dist/main.js
    healthCheckPath: /health
    autoDeployTrigger: "off"
    envVars:
      - key: NODE_VERSION
        value: 24.15.0
```

**Why not Terraform for this too?** Render publishes a Terraform provider, and I tried it first. Version 1.9.1 sends a `maintenance_mode` field on every create and update of a web service, and Render rejects that field for free services, so a change to a free service fails until [an upstream fix](https://github.com/render-oss/terraform-provider-render/pull/105) is released. A free tier is the point of this series, so I moved Render out of Terraform instead of working around the provider. A Blueprint keeps the services as code in the repository, supports `plan: free`, and Render applies it on its own side. The cost is a second tool next to Terraform. If a provider release fixes the bug, the services can move back.

Three details are worth reading twice.

The build runs Turborepo with a filter, so it builds the API, the shared types and generates the Prisma client first, the same way `pnpm check` does. The start command runs the compiled file from the repository root. On Render the build succeeded on the free plan, and the API started with the database URLs set.

The start command is how migrations reach the database: it runs `db:deploy`, then starts the API. A failed migration exits before the API starts, so the new version never goes live and Render keeps serving the old one. We would normally use Render's pre-deploy command for this, but Render skips it on the free plan ([Render: deploys](https://render.com/docs/deploys#pre-deploy-command)). Migrate-on-start is the same idea with one cost: every restart re-runs `db:deploy`. It is idempotent and takes a Postgres advisory lock, so that is safe, but a restart waits for it. In my run Corepack downloaded pnpm on every start (about five to ten seconds), which adds to the wait. The `prisma` CLI was present at runtime, so the migration ran. If you pay for the instance, move the command to `preDeployCommand`.

And `autoDeployTrigger: "off"`: for now, Render never deploys by itself, so nothing deploys before CI exists. Part 7 switches staging to Render's own `checksPass` trigger, which deploys a push to `main` only after the GitHub checks pass, so a commit that fails CI cannot reach staging. Production stays off and deploys only when you ask.

### Create the services, then connect Doppler

The Blueprint is applied once, with the Render CLI's early-access Blueprint commands. Log in, validate the file, create the Blueprint and approve its plan.

**Dashboard step:** first [install the Render GitHub app](https://github.com/apps/render/installations/new) and include your repository under **Repository access**. Without it Render can still build a public repository, but is never told about a push. Nothing fails and nothing warns you: staging just stops deploying once part 7 turns automatic deploys on.

The CLI creates everything in its active workspace, so if you belong to more than one, pick the right one first:

```bash
render login
render workspace set
render blueprints validate render.yaml
render ea blueprints create --repo https://github.com/<you>/<repo> --branch main --output json
render ea blueprints plan <blueprint-id>
render ea blueprints approve <blueprint-id> --output json
```

Run `create` only once. Every `create` makes another Blueprint, and Render refuses to approve a second one with the same name. If a later step fails, run `plan` and `approve` again with the ID you already have.

`create` prints the Blueprint ID. Render creates both services on the free plan. It appends a random suffix to each name (mine was `template-stg-api-yk87`), because it does not adopt existing resources by default. Their first deploy fails, because the secrets are not there yet. That is expected: in my run it failed with `Connection url is empty` from `prisma migrate deploy`.

**Dashboard step:** the secrets arrive through Doppler's Render integration, and Doppler has no CLI or API for creating it. In Render, create an API key. In Doppler, open the project, then Integrations, Render, paste the key and click Connect. For each config (`stg`, `prd`) pick the matching service and click Set Up Integration. Doppler then writes `DATABASE_URL` and the other secrets into the service and keeps them in sync. The Blueprint lists only `NODE_VERSION`, and Render keeps variables a Blueprint does not list ([Render: Blueprint spec](https://render.com/docs/blueprint-spec)), so a later Blueprint sync should not remove what Doppler wrote. I did not run the Doppler integration. To test the rest, I set the two database URLs and `CORS_ORIGIN` on the stg service directly, redeployed, and the logs showed the migration applied, the API started and the deploy go live. If you run it, check that a later Blueprint sync leaves Doppler's variables alone.

The Doppler plan limits how many syncs you get. If you have none left, copy the values by hand, once per config. This is for macOS and prints nothing; set `CORS_ORIGIN` in the config first if your web app is not on the default:

```bash
doppler secrets download --project template --config stg --no-file --format env-no-quotes | grep -E '^(DATABASE_URL|DIRECT_URL|CORS_ORIGIN)=' | pbcopy
```

In Render, open the service's **Environment** page, choose **Add from .env**, paste and save. Then clear the clipboard with `pbcopy < /dev/null`. Repeat this after any change in Doppler.

After the integration, deploy from the CLI instead of the dashboard:

```bash
render deploys create <service-id> --wait
```

### The plan change: no Doppler in Terraform

The series plan said Terraform would provision Doppler too. It does not, and the reason is the same as the Neon one. Doppler's own docs warn that secret values written through Terraform end up in the state files, and that writing secrets needs a personal token ([Doppler: Terraform](https://docs.doppler.com/docs/terraform)). Part 4 was about keeping secrets out of places you could leak them. A state bucket is one of those places. The three environments already exist in a new Doppler project, so there is little structure left to provision. If you accept secrets in state, a later version can add `doppler_service_token` and `doppler_secret`. The decision and the alternatives are in [ADR-0009](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.6.0/docs/adr/0009-neon-and-render-per-environment.md).

### The cost of the free plan

The free plan costs nothing, but it has two limits, and you should know them before you rely on it.

- **Cold starts.** Free web services spin down after 15 minutes without traffic and take about a minute to start ([Render: free instances](https://render.com/docs/free)). I did not measure it myself. That is fine for `stg`. For a production service people depend on, it is not.
- **No pre-deploy command.** Render skips it on the free plan, which is why the start command runs the migrations (see above).

To move an environment to a paid plan, change `plan: free` for that service in `render.yaml` and move the migration to `preDeployCommand`. Check the price in the Render dashboard first.

## Step 3: Wire the environments

Each environment folder configures the Neon provider and sets the one thing that differs, the environment name:

```hcl
# The credential comes from NEON_API_KEY.
provider "neon" {}

module "environment" {
  source = "../../modules/environment"

  project     = "template"
  environment = "stg"
}
```

The three folders still differ by one line, so we keep them separate, as in part 5. A test in the module checks that production is deletion protected and that the Neon project carries the environment name. It plans against a mock provider (`mock_provider "neon" {}`), so it needs no credentials, only `terraform init` to download the provider. Run it with `terraform test` in the module folder. The test passes in CI.

Adding the Neon provider also changes the dependency lock files. `terraform init` writes a `.terraform.lock.hcl` next to the module and each environment folder, and they are meant to be committed, not git-ignored.

The setup steps are in [`infra/README.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.6.0/infra/README.md):

```bash
cd infra/envs/stg
doppler run -- terraform apply
```

CI is unchanged from part 5: it runs `fmt`, `validate` and `terraform test`, now with the Neon provider to download. It never applies.

## Swap it

| Layer | Used here | Alternatives | Effort to change |
| --- | --- | --- | --- |
| API host | Render, a Blueprint | Fly.io, Railway, Cloud Run | Half a day: new config file, new release step. The app does not change. |
| Database host | Neon, a project per environment | Supabase, a branch per environment, RDS | An hour, plus moving data. |
| Secret delivery | Doppler integration | Terraform-written secrets (in state), Doppler CLI in the start command | Minutes, but read the state warning first. |

The notes are in [`docs/swapping/hosting.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.6.0/docs/swapping/hosting.md).

## What I would do differently

First, one link has not been run: the Doppler to Render integration. I ran the rest on a real staging environment, and the setup needed corrections: an organization ID for Neon, a Neon API key I had left out of the setup list, and the R2 keys for the state backend. Expect the same kind of surprise on your accounts.

Second, I would not ship a beta provider in a template if a stable one existed. Neon said v1 was one to two weeks away when I read the announcement, so I pinned the beta and made the pin loud. Check it before you copy it.

Third, the dashboard steps (the API keys, the Doppler integration) are the weak part of "everything as code". They exist because secrets and state do not mix, and because I would not rely on a locally built provider. I prefer a one-time dashboard step to a password in a bucket or a workaround on every machine. Every other step is a command. If the Render provider fixes free-plan updates, the services can move into Terraform.

## Try it

```bash
git clone --branch v0.6.0 https://github.com/sonalip9/fullstack-monorepo-template.git
cd fullstack-monorepo-template/infra/modules/environment
terraform init -backend=false
terraform test
```

If you started your own project from the template, compare your repo against the tag with `git diff v0.5.1 v0.6.0`.

> **Starting your own project?** You can now create one from the latest version of the template:
>
> ```bash
> npm create @sonalip9/fullstack-monorepo@latest my-app
> ```
>
> The latest version may be ahead of this post. To follow along with the code exactly as described here, use the tagged `git clone` command for this post.

## What is next

The infrastructure exists, but code only reaches it when you deploy by hand. In part 7 we add GitHub Actions: a pipeline that tests every change, Render deploying staging only after those checks pass, a manual production release with the Render CLI, and a way back, with migrations running on start.

## References

**Official documentation**

- Neon: [Terraform provider](https://neon.com/docs/reference/terraform), [migrating from `kislerdm/neon`](https://neon.com/docs/reference/terraform-migrate), [announcement](https://neon.com/blog/official-neon-terraform-provider), [plans](https://neon.com/docs/introduction/plans)
- Render: [Blueprint spec](https://render.com/docs/blueprint-spec), [infrastructure as code](https://render.com/docs/infrastructure-as-code), [deploys and the pre-deploy command](https://render.com/docs/deploys#pre-deploy-command), [free instances](https://render.com/docs/free)
- Doppler: [Terraform provider](https://docs.doppler.com/docs/terraform)
- Neon CLI: [`neonctl connection-string`](https://github.com/neondatabase/neonctl)
- Terraform: [ephemeral resources](https://developer.hashicorp.com/terraform/language/resources/ephemeral), [tests and mock providers](https://developer.hashicorp.com/terraform/language/tests)

**Template files at `v0.6.0`**

- Module: [`infra/modules/environment`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.6.0/infra/modules/environment)
- Blueprint: [`render.yaml`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.6.0/render.yaml)
- Environments: [`infra/envs`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.6.0/infra/envs)
- Decisions: [ADR-0009](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.6.0/docs/adr/0009-neon-and-render-per-environment.md), [`docs/swapping/hosting.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.6.0/docs/swapping/hosting.md)
