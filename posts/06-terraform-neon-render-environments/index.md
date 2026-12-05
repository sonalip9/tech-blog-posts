---
title: "Terraform for side projects, part 2: a Neon project and a Render service per environment"
subtitle: "Turn the environment module into real infrastructure, keep database passwords out of Terraform state, and put a cost guardrail in the module instead of in your head."
seoTitle: "Terraform with Neon and Render: one environment module, three environments"
slug: "terraform-neon-render-environment-module"
series: "fullstack-monorepo"
seriesPart: 6
templateTag: "v0.6.0"
tags: ["terraform", "neon", "render", "infrastructure-as-code", "postgres", "monorepo"]
cover: "assets/cover.png"
status: draft
hashnodeUrl: ""
publishedAt: ""
---

<!-- DRAFT NOTES (delete before publishing)
- NOT RUN: no Terraform CLI, and no Neon, Render, Cloudflare or Doppler account was used. Every resource shape comes from provider docs read on 2026-12-03. Run `terraform test`, then a real `terraform apply` in stg, and correct this post to match. Search for TODO(verify).
- PLAN CHANGE vs SERIES.md: the plan said "provision Neon, Render and Doppler". Doppler is NOT provisioned by Terraform here (secrets would land in state). Sonali to confirm, or change the series row and ADR-0009.
- COST: the module defaults to Render's free plan, as the author's other project does. The provider's docs list paid plans only, so creating a free service is confirmed from that project, not from running this module. Updates to a free service fail on provider 1.9.1 (upstream PR #105).
- The Neon provider is beta (0.19.0-beta.4). Check for a stable release before publishing; if it shipped v1, update the pin and the post.
- Render's $7/month row was read on 2026-12-03; whether it is the `starter` plan was not confirmed.
-->

## In short

- Part 5 built an `environment` module that only named things. Now it creates a Neon project per environment and, for staging and production, a Render web service for the API.
- Database passwords never pass through Terraform. The official Neon provider hands out connection strings as ephemeral values that are not stored in state, so you copy two URLs into Doppler by hand, once per environment.
- The Render service is on the free plan by default, with a cost guardrail that allows only `free`, `starter` and `standard`. Migrations run in the start command, because the free plan skips Render's pre-deploy command. The dev environment skips the service and runs the API locally.
- This part changes one thing in the series plan: Terraform does not manage Doppler. The post explains why.
- The code for this post is tagged [`v0.6.0`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.6.0).

## How this series works

This is part 6 of a series on building a fullstack TypeScript monorepo in your own repo, layer by layer. A public template repo holds the finished result of each part, and each part ends at a git tag. Part 5 set up Terraform with remote state on Cloudflare R2 and an `environment` module with tests. Part 7 adds CI/CD and releases on top of what we create here.

## What you will have at the end

One `terraform apply` per environment creates its database project and, where it makes sense, its API service:

| Environment | Neon project | Render service | Deploys |
| --- | --- | --- | --- |
| `dev` | `template-dev` | none, run the API locally | |
| `stg` | `template-stg` | `template-stg-api`, free plan | on every push to `main` |
| `prd` | `template-prd` | `template-prd-api`, free plan | on request (part 7) |

Here is the finished state, as far as you can check it without cloud accounts. Clone the tag and run the module's tests, which use mocked providers:

```bash
git clone --branch v0.6.0 https://github.com/sonalip9/fullstack-monorepo-template.git
cd fullstack-monorepo-template/infra/modules/environment
terraform init -backend=false
terraform test
```

An apply is a different matter. It creates real Neon and Render resources, so this post does not ask you to run one. The free plan costs nothing, but it has limits. "The cost of deploying" below lists them. To run what CI runs for the TypeScript code, use `pnpm check` from the repo root. This is what one apply creates:

<!-- Hashnode: upload assets/stg-environment-part-6.png in the editor; it gives you a CDN URL to use instead of the relative path below. -->
![What one apply creates in stg: terraform apply in envs/stg creates a Neon project (template-stg) and a Render web service (template-stg-api). The connection URLs are copied by hand, once, from the Neon console into the Doppler stg config, which Doppler syncs to Render through its integration. Render runs db:deploy against Neon as its pre-deploy command.](assets/stg-environment-part-6.png)

## What you need

| Tool | Version or plan |
| --- | --- |
| Terraform | 1.10 or newer (ephemeral resources need 1.10); checked with 1.17.3 |
| Neon provider | `neondatabase/neon` 0.19.0-beta.4, pinned exactly |
| Render provider | `render-oss/render` 1.9.1, pinned exactly |
| Neon | Free plan: 100 projects, 100 CU-hours per project per month, 1 GB storage per project ([plans](https://neon.com/docs/introduction/plans)) |
| Render | A free web service for each environment that deploys, with limits. See "The cost of deploying" below. |
| Credentials | `NEON_API_KEY`, `RENDER_API_KEY`, `RENDER_OWNER_ID`, in Doppler with the Cloudflare ones from part 5 |

### Options for the API host

| Option | Pick it when | Notes |
| --- | --- | --- |
| Render (used here) | You want a Node service built from GitHub and a Terraform provider. | The provider's free-plan support has a bug on updates (see below). |
| Fly.io | You are fine writing a Dockerfile. | Check current pricing and allowances. TODO(verify) |
| Railway | You like its deploy flow. | No permanent free tier when this was written. TODO(verify) |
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

**Use the official provider.** The community provider `kislerdm/neon` was the one every older guide uses. Its repository was archived on 11 September 2026, and Neon now ships `neondatabase/neon` ([migration guide](https://neon.com/docs/reference/terraform-migrate)). It is still in beta, so we pin `0.19.0-beta.4` exactly and the draft notes ask you to check for a stable release. Guides written for the old provider use blocks (`branch { ... }`) where the new one uses attributes (`branch = { ... }`), and `"yes"` and `"no"` strings where the new one uses booleans.

**Where is the password?** Not in Terraform, on purpose. The old provider exposed `connection_uri` as a computed attribute, so the password ended up in state. The new one only gives out connection strings through an ephemeral resource, `neon_connection_uri`, and says it does not store passwords or connection strings in state ([Neon: Terraform](https://neon.com/docs/reference/terraform)).

That has a consequence worth understanding. Terraform does not let you pass an ephemeral value into an ordinary resource argument. So you cannot write the connection string into a Render variable or a Doppler secret from Terraform. The module exposes the one thing it can, the pooled host name, as an output:

```hcl
output "neon_host_pooler" {
  description = "Pooled host name of the database. Not secret. Part of DATABASE_URL, which is entered in Doppler."
  value       = neon_project.this.primary_compute.host_pooler
}
```

After the apply, you copy the pooled and the direct connection string from the Neon console into Doppler, as `DATABASE_URL` and `DIRECT_URL`, in the config for that environment. This is the same pair of variables from part 3. It is two minutes, once per environment, and the password never touches a file or a state bucket. TODO(verify): confirm the attribute `primary_compute.host_pooler` and whether your account needs `org_id`.

## Step 2: Render, and why Terraform stops at secrets

The API service is a `render_web_service`. Here is its core, trimmed:

```hcl
resource "render_web_service" "api" {
  count = var.deploy_api ? 1 : 0

  name   = "${local.name}-api"
  plan   = var.render_plan
  region = var.render_region

  runtime_source = {
    native_runtime = {
      runtime       = "node"
      auto_deploy   = !local.is_production
      branch        = var.repo_branch
      repo_url      = var.repo_url
      build_command = "corepack enable && pnpm install --frozen-lockfile && pnpm turbo run build --filter=@template/api"
    }
  }

  start_command     = "pnpm --filter @template/api db:deploy && node apps/api/dist/main.js"
  health_check_path = "/health"
}
```

Three details are worth reading twice.

The build runs Turborepo with a filter, so it builds the API, the shared types and generates the Prisma client first, the same way `pnpm check` does. The start command runs the compiled file from the repository root. We checked the compiled API locally with `node dist/main.js` and a real Postgres in part 3. TODO(verify): the Render build itself was not run.

The start command is how migrations reach the database: it runs `db:deploy`, then starts the API. A failed migration exits before the API starts, so the new version never goes live and Render keeps serving the old one. We would normally use Render's pre-deploy command for this, but Render skips it on the free plan ([Render: deploys](https://render.com/docs/deploys#pre-deploy-command)). Migrate-on-start is the same idea with one cost: every restart re-runs `db:deploy`. It is idempotent and takes a Postgres advisory lock, so that is safe, but a restart waits for it. If you pay for the instance, move the command to `pre_deploy_command`. Part 7 builds on this.

And `auto_deploy = !local.is_production`: staging redeploys on every push to `main`, and production never does. A production release is a decision, and part 7 gives it a button.

### Secrets: Doppler to Render, not Terraform to Render

The service has no secret variables in Terraform. Doppler's Render integration writes `DATABASE_URL` and the others into the service, and you set it up once per environment in the Doppler dashboard. TODO(verify): do this once and note the exact labels. Terraform sets only `NODE_VERSION` and `CORS_ORIGIN`, and then ignores the service's variables:

```hcl
  lifecycle {
    # Doppler adds the secrets to this service. Without this, the next apply
    # would try to remove every variable Terraform does not know about.
    ignore_changes = [env_vars]
  }
```

Without that block, Terraform sees variables it did not create and plans to delete them. I have not seen this happen with the Render provider, which is why it is marked as unverified in the ADR. The block is the safe default.

### The plan change: no Doppler in Terraform

The series plan said Terraform would provision Doppler too. It does not, and the reason is the same as the Neon one. Doppler's own docs warn that secret values written through Terraform end up in the state files, and that writing secrets needs a personal token ([Doppler: Terraform](https://docs.doppler.com/docs/terraform)). Part 4 was about keeping secrets out of places you could leak them. A state bucket is one of those places. The three environments already exist in a new Doppler project, so there is little structure left to provision. If you accept secrets in state, a later version can add `doppler_service_token` and `doppler_secret`. The decision and the alternatives are in [ADR-0009](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.6.0/docs/adr/0009-neon-and-render-per-environment.md).

## Step 3: A cost guardrail, with a test

The brief for this series is a free setup, so the module defaults to Render's free plan. The provider's documentation lists `starter` and larger plans for the `plan` argument ([provider docs](https://github.com/render-oss/terraform-provider-render)), but a free service can be created with `plan = "free"`. That is how my other project runs. Free is a default, and the module should still make a paid plan a deliberate choice. The guardrail is a validation:

```hcl
variable "render_plan" {
  description = "Render instance plan. A cost guardrail: free by default, and only the two smallest paid plans are allowed."
  type        = string
  default     = "free"

  validation {
    condition     = contains(["free", "starter", "standard"], var.render_plan)
    error_message = "render_plan must be free, starter or standard. Raise this list on purpose if you need more."
  }
}
```

A bigger plan needs a one-line change that shows up in a pull request, instead of a typo in a variable file. Two tests prove the guardrail works, and a third proves that dev does not create a service at all:

```hcl
run "defaults_to_the_free_render_plan" {
  command = plan

  variables {
    project     = "template"
    environment = "stg"
    deploy_api  = true
  }

  assert {
    condition     = render_web_service.api[0].plan == "free"
    error_message = "The Render plan should default to free."
  }
}

run "rejects_a_plan_above_standard" {
  command = plan

  variables {
    project     = "template"
    environment = "stg"
    deploy_api  = true
    render_plan = "pro"
  }

  expect_failures = [var.render_plan]
}

run "does_not_deploy_the_api_by_default" {
  command = plan

  variables {
    project     = "template"
    environment = "dev"
  }

  assert {
    condition     = length(render_web_service.api) == 0
    error_message = "No Render service should exist unless deploy_api is true."
  }
}
```

The tests plan against mock providers (`mock_provider "neon" {}` and `mock_provider "render" {}`), so they need no credentials. They do need `terraform init` to download the providers, which CI can do. Run them with `terraform test` in the module folder. TODO(verify): run them, and fix assertions that reference attributes the mocks do not set.

### The cost of deploying

The free plan costs nothing, but it has three limits, and you should know them before you apply.

- **Cold starts.** Free web services spin down after 15 minutes without traffic and take about a minute to start ([Render: free instances](https://render.com/docs/free)). That is fine for `stg`. For a production service people depend on, it is not.
- **No pre-deploy command.** Render skips it on the free plan, which is why the start command runs the migrations (see Step 2).
- **Updates fail on provider 1.9.1.** The provider sends a `maintenance_mode` field on every create and update, and Render rejects that field for free services. A change to a free service fails until [upstream PR #105](https://github.com/render-oss/terraform-provider-render/pull/105), which skips the field on the free plan, is released. At the time of writing v1.9.1 is the latest release. The template ships a workaround: `infra/scripts/build-render-provider.sh` builds the provider from that PR's reviewed commit, pinned by SHA, and writes a Terraform CLI config that points at it:

  ```bash
  infra/scripts/build-render-provider.sh
  export TF_CLI_CONFIG_FILE="$PWD/infra/.local-providers/terraformrc"
  ```

  Export the variable in every shell that runs Terraform for `stg` or `prd`, then run `terraform init`. Terraform prints "Provider development overrides are in effect", which is expected. It needs `git` and `go`, it only affects your machine, and CI does not use it because the tests run against mock providers. When a release includes the fix, delete the script. I built the provider from the pinned commit in a sandbox; I have not applied against a real Render account. TODO(verify): create and then update a free service with it.

If you move an environment to `starter`, Render's pricing page lists a "Less than 1 CPU, 512 MB RAM" instance at $7 a month ([pricing](https://render.com/pricing), read on 3 December 2026). I could not confirm that this row is the `starter` plan, so check the price in the dashboard first. Then move the migration back to `pre_deploy_command`.

## Step 4: Wire the environments

Each environment folder configures the two providers and sets the one thing that differs:

```hcl
# Credentials come from NEON_API_KEY, RENDER_API_KEY and RENDER_OWNER_ID.
provider "neon" {}
provider "render" {}

module "environment" {
  source = "../../modules/environment"

  project     = "template"
  environment = "stg"
  deploy_api  = true
}
```

`dev` has `deploy_api = false`. The three folders still differ by two lines, so we keep them separate, as in part 5. The setup steps are in [`infra/README.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.6.0/infra/README.md):

```bash
cd infra/envs/stg
doppler run -- terraform apply
terraform output
```

CI is unchanged from part 5: it runs `fmt`, `validate` and `terraform test`, now with two more providers to download. It never applies.

## Swap it

| Layer | Used here | Alternatives | Effort to change |
| --- | --- | --- | --- |
| API host | Render | Fly.io, Railway, Cloud Run | Half a day: new resource in the module, new release step. The app does not change. |
| Database host | Neon, a project per environment | Supabase, a branch per environment, RDS | An hour, plus moving data. |
| Secret delivery | Doppler integration | Terraform-written secrets (in state), Doppler CLI in the start command | Minutes, but read the state warning first. |

The notes are in [`docs/swapping/hosting.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.6.0/docs/swapping/hosting.md).

## What I would do differently

First, nothing here has been applied. I wrote the resources from the providers' documentation and the module's tests plan against mocks, which checks my module and not the providers. The first real `terraform apply` in staging is where I expect corrections, and this post will change when it happens.

Second, I would not ship a beta provider in a template if a stable one existed. Neon said v1 was one to two weeks away when I read the announcement, so I pinned the beta and made the pin loud. Check it before you copy it.

Third, the two manual steps (copying the URLs, adding the Doppler integration) are the weak part of "everything as code". They exist because secrets and state do not mix, and I prefer a manual step to a password in a bucket. If Terraform learns to pass ephemeral values into write-only arguments for these providers, the steps can go.

## Try it

```bash
git clone --branch v0.6.0 https://github.com/sonalip9/fullstack-monorepo-template.git
cd fullstack-monorepo-template/infra/modules/environment
terraform init -backend=false
terraform test
```

If you started your own project from the template, compare your repo against the tag with `git diff v0.5.0 v0.6.0`.

## What is next

The infrastructure exists, but code only reaches it when you push to `main` and, in production, never. In part 7 we add GitHub Actions: a pipeline that tests every change, a staging deploy on merge, and a manual production release with a rollback, with migrations running before each deploy.

## References

**Official documentation**

- Neon: [Terraform provider](https://neon.com/docs/reference/terraform), [migrating from `kislerdm/neon`](https://neon.com/docs/reference/terraform-migrate), [announcement](https://neon.com/blog/official-neon-terraform-provider), [plans](https://neon.com/docs/introduction/plans)
- Render: [Terraform provider](https://github.com/render-oss/terraform-provider-render), [deploys and the pre-deploy command](https://render.com/docs/deploys#pre-deploy-command), [free instances](https://render.com/docs/free), [pricing](https://render.com/pricing)
- Doppler: [Terraform provider](https://docs.doppler.com/docs/terraform)
- Terraform: [ephemeral resources](https://developer.hashicorp.com/terraform/language/manage-sensitive-data/ephemeral), [tests](https://developer.hashicorp.com/terraform/language/tests), [mock providers](https://developer.hashicorp.com/terraform/language/tests/mocking)

**Template files at `v0.6.0`**

- Module: [`infra/modules/environment`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.6.0/infra/modules/environment)
- Environments: [`infra/envs`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.6.0/infra/envs)
- Decisions: [ADR-0009](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.6.0/docs/adr/0009-neon-and-render-per-environment.md), [`docs/swapping/hosting.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.6.0/docs/swapping/hosting.md)
