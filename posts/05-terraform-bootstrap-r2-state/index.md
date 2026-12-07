---
title: "Terraform for side projects, part 1: a bootstrap layer and remote state on Cloudflare R2"
subtitle: "Create the bucket that holds Terraform state, keep dev, staging and production apart, and test a reusable environment module without any cloud credentials."
seoTitle: "Terraform remote state on Cloudflare R2, with a tested environment module"
slug: "terraform-bootstrap-remote-state-cloudflare-r2"
series: "fullstack-monorepo"
seriesPart: 5
templateTag: "v0.5.1"
tags: ["terraform", "cloudflare", "r2", "infrastructure-as-code", "devops", "monorepo"]
cover: "assets/cover.png"
status: draft
hashnodeUrl: ""
publishedAt: ""
---

<!-- DRAFT NOTES (delete before publishing)
- RUN: `terraform fmt`, `validate` and `test` pass on Terraform 1.17.3 in the template's CI. The author ran the bootstrap `terraform apply` against a real Cloudflare account on 2026-12-05 and it created the R2 bucket (after fixing the token permission and the Doppler variable name). NOT run: `terraform init` against that bucket as a backend, and `plan` in an environment folder. Search for TODO(verify).
- OPEN QUESTION FROM THE BRIEF, DECIDED HERE: the IaC tool is Terraform (SERIES.md listed it as the default). OpenTofu and Pulumi are in the options table. Sonali to confirm or change.
- Facts read on 2026-12-03: R2 pricing, R2 token docs, Terraform S3 backend docs, cloudflare provider 5.29.0 (registry JSON), Terraform 1.17.3 (releases index). Re-check before publishing.
- Unverified: that `use_lockfile` works on R2 (R2 supports conditional writes; whether Terraform's lock uses them was not confirmed).
-->

## In short

- Parts 3 and 4 gave the API a database and secrets, both set up by hand. From here the setup becomes code: Terraform, in an `infra/` folder in the same monorepo.
- This part builds three things: a one-time bootstrap layer that creates a Cloudflare R2 bucket for Terraform state, one folder per environment (`dev`, `stg`, `prd`) with its own state file, and a small `environment` module that has real tests and needs no credentials.
- The series plan left one question open: which infrastructure-as-code tool. This post picks Terraform and says why, with OpenTofu and Pulumi in the options table.
- The code for this post is tagged [`v0.5.1`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.5.1).

## How this series works

This is part 5 of a series on building a fullstack TypeScript monorepo in your own repo, layer by layer. A public template repo holds the finished result of each part, and each part ends at a git tag. Parts 1 to 4 built the monorepo, the API, two frontends, a database and secrets handling. Part 6 uses what we build here to create a Neon project per environment, with the Render services in a Blueprint file, and part 7 deploys to them.

## What you will have at the end

Infrastructure is now code. Terraform describes three environments, `dev`, `stg` and `prd`, each with its own state file in a Cloudflare R2 bucket. A one-off bootstrap layer creates that bucket, and one reusable module holds what every environment shares. This part creates no cloud resource except the bucket, and the module's tests run without a cloud account.

Here is the finished state. Clone the tag and run the module's tests with [Terraform](https://developer.hashicorp.com/terraform/install) installed:

```bash
git clone --branch v0.5.1 https://github.com/sonalip9/fullstack-monorepo-template.git
cd fullstack-monorepo-template/infra/modules/environment
terraform init -backend=false
terraform test
```

To run what CI runs for the TypeScript code, use `pnpm check` from the repo root. CI also checks Terraform formatting and validity. This is the layout:

```text
infra/
├── bootstrap/            # run once, by hand, with local state: creates the R2 state bucket
├── modules/environment/  # reusable module: naming, labels, deletion protection (tested)
└── envs/
    ├── dev/              # one folder per environment, each with its own state file
    ├── stg/
    └── prd/
```

<!-- Hashnode: upload assets/state-layout-part-5.png in the editor; it gives you a CDN URL to use instead of the relative path below. -->
![Where Terraform state lives: infra/bootstrap, with local state, creates the R2 bucket that holds Terraform state. The dev, stg and prd environments each keep state in that bucket under envs/<name>/terraform.tfstate, and all three use the shared modules/environment module.](assets/state-layout-part-5.png)

## What you need

| Tool | Version or plan |
| --- | --- |
| Terraform | 1.10 or newer; the template is checked with 1.17.3 ([releases](https://releases.hashicorp.com/terraform/)) |
| Cloudflare provider | 5.29.0, pinned exactly |
| Cloudflare account | R2 free tier: 10 GB-month of storage, 1 million Class A and 10 million Class B requests a month, free egress ([R2 pricing](https://developers.cloudflare.com/r2/pricing/), read on 3 December 2026) |
| Everything else | as in part 4, including Doppler |

R2 is on the free tier for a state bucket (state is kilobytes). Cloudflare may still ask for a payment method when you enable R2. **Dashboard step:** enabling R2 happens in the Cloudflare dashboard, under R2 Object Storage. TODO(verify): check this on a fresh account.

## Choosing the tool

The series brief left this open, so here is the decision. Terraform, for three reasons: later parts need a Neon provider, and Neon publishes an official one for Terraform; most guides and tools name it first; and plain HCL is easy to skim in a repository.

### Options for infrastructure as code

| Option | Pick it when | Notes |
| --- | --- | --- |
| Terraform (used here) | You want the widest provider and guide support. | Business Source License 1.1 for versions from 1.6.0 ([license](https://github.com/hashicorp/terraform/blob/main/LICENSE)). Fine for your own projects. |
| OpenTofu | The license matters to you, or you want an open-source fork. | Describes itself as a drop-in replacement ([opentofu.org](https://opentofu.org/)). The folders in this post work with it. |
| Pulumi | You would rather write TypeScript than HCL. | Brings a second set of concepts and a state backend to choose. |
| AWS CloudFormation or CDK | Everything you run is in AWS. | This template uses no AWS services. |

### Options for the state store

| Option | Pick it when | Notes |
| --- | --- | --- |
| Cloudflare R2 (used here) | You want free, S3-compatible state without an AWS account. | Needs the S3-backend `skip_*` settings. |
| AWS S3 | You already have an AWS account. | The best-trodden path. |
| Google Cloud GCS | You live in Google Cloud. | Built-in locking. |
| HCP Terraform | You want hosted state and runs. | One more service to depend on. |

## Step 1: A module you can test offline

We start with the part that needs no cloud: the `environment` module. It validates its inputs and builds names. This is [`variables.tf`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.5.1/infra/modules/environment/variables.tf):

```hcl
variable "environment" {
  description = "Which environment this is. Decides naming and deletion protection."
  type        = string

  validation {
    condition     = contains(["dev", "stg", "prd"], var.environment)
    error_message = "environment must be one of: dev, stg, prd."
  }
}
```

And [`main.tf`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.5.1/infra/modules/environment/main.tf), which builds a name prefix, labels and a production flag:

```hcl
locals {
  name          = "${var.project}-${var.environment}"
  is_production = var.environment == "prd"

  labels = {
    project     = var.project
    environment = var.environment
    managed_by  = "terraform"
  }
}
```

It creates no resources yet. Part 6 adds them. Starting here means the naming and protection rules exist, with tests, before any real resource depends on them.

Terraform has a built-in test command. A test file lists `run` blocks, each with inputs and assertions, and `command = plan` means nothing is created. This is one of them, plus one that expects a failure:

```hcl
run "protects_production" {
  command = plan

  variables {
    project     = "template"
    environment = "prd"
  }

  assert {
    condition     = output.deletion_protection == true
    error_message = "Production should be deletion protected."
  }
}

run "rejects_an_unknown_environment" {
  command = plan

  variables {
    project     = "template"
    environment = "prod"
  }

  expect_failures = [var.environment]
}
```

The second test matters because it checks the guardrail itself: the typo `prod` must not get through. Run all of them with `terraform test` ([Terraform: tests](https://developer.hashicorp.com/terraform/language/tests)).

## Step 2: The bootstrap problem

Terraform keeps a state file, a record of what it created. Shared state needs a shared place, and we want that place to be code too. But the bucket that holds the state cannot be created by code whose state is in that bucket. So the first layer is different: `infra/bootstrap` is run once, by hand, with its state in a local file.

```hcl
terraform {
  required_version = ">= 1.10"

  required_providers {
    cloudflare = {
      source  = "cloudflare/cloudflare"
      version = "5.29.0"
    }
  }
}

# The API token is read from the CLOUDFLARE_API_TOKEN environment variable.
provider "cloudflare" {}
```

The exact `version` pins what you asked for. The dependency lock file, `.terraform.lock.hcl`, records what `terraform init` actually installed, including checksums for the provider package. HashiCorp says to [include it in version control](https://developer.hashicorp.com/terraform/language/files/dependency-lock), so the template commits one per folder and does not git-ignore it (the `.terraform` line in `.gitignore` only matches the plugin cache directory). Expect that file to change whenever you add a provider, change a version or run `terraform init -upgrade`, and review the diff like any other dependency change.

The bucket itself is one resource, protected against an accidental `terraform destroy`:

```hcl
resource "cloudflare_r2_bucket" "state" {
  account_id = var.CLOUDFLARE_ACCOUNT_ID
  name       = var.state_bucket_name
  location   = var.state_bucket_location

  lifecycle {
    # Losing this bucket loses the record of everything Terraform manages.
    prevent_destroy = true
  }
}
```

`location` is only a hint, honoured when the bucket is first created, and it takes one of `apac`, `eeur`, `enam`, `weur`, `wnam` or `oc` ([provider docs](https://github.com/cloudflare/terraform-provider-cloudflare/blob/main/docs/resources/r2_bucket.md)).

### Credentials

Nothing secret goes in a file. The provider reads `CLOUDFLARE_API_TOKEN`. To create buckets the token needs the Account → _Workers R2 Storage_ → _Edit_ permission. **Dashboard step:** create it under My Profile → API Tokens → Create Custom Token ([R2 API tokens](https://developers.cloudflare.com/r2/api/tokens/#permissions)). A separate R2 token with object read and write gives the S3 access key pair that the backend uses. For R2, the Access Key ID is the token's `id` and the Secret Access Key is the SHA-256 hash of the token's `value`, and the dashboard shows the pair once at creation.

All four values live in a second Doppler project, `template-infra`, so the application's configs never hold infrastructure credentials. Create the project and add the four values from the repository root. With a single name and no value, the CLI asks for the value, so a token never lands in your shell history:

```bash
doppler projects create template-infra --description "Terraform credentials"
doppler secrets set CLOUDFLARE_API_TOKEN --project template-infra --config dev
doppler secrets set TF_VAR_CLOUDFLARE_ACCOUNT_ID --project template-infra --config dev
doppler secrets set AWS_ACCESS_KEY_ID --project template-infra --config dev
doppler secrets set AWS_SECRET_ACCESS_KEY --project template-infra --config dev
```

Each command prompts for the value: paste it, press Enter twice, type a `.` on its own line and press Enter. On macOS you can pipe the copied value instead, for example `pbpaste | doppler secrets set CLOUDFLARE_API_TOKEN --project template-infra --config dev`. Check the result with `doppler run -- sh -c 'printenv CLOUDFLARE_API_TOKEN | wc -c'` from `infra/`, which must print more than 1.

**Dashboard step:** the two Cloudflare tokens themselves can only be created in the dashboard, because creating a token needs a token. Create the second one, the R2 token, after the bootstrap in step 1: in the dashboard open R2 Object Storage, then API, Manage API Tokens, Create Account API token, choose Object Read & Write and apply it to the state bucket only. It shows the Access Key ID and the Secret Access Key once, so store them in Doppler straight away. The bootstrap does not need the two `AWS_` values, so set them after it. Terraform reads a variable from `TF_VAR_<name>` with the same capitalisation, and Doppler only allows uppercase secret names, so the Terraform variable is called `CLOUDFLARE_ACCOUNT_ID`. The account ID is not a secret: in the Cloudflare dashboard open Workers & Pages and copy **Account ID** under Account Details ([Cloudflare: find your account ID](https://developers.cloudflare.com/fundamentals/account/find-account-and-zone-ids/)). `doppler.yaml` from part 4 gets a second entry with `path: infra`. Once the file has two entries, every entry needs a `path`, so the first one gets `path: ./`. Create this project before you run `pnpm secrets:setup` again, or that command fails on the new entry:

```yaml
setup:
  - project: template
    config: dev
    path: ./
  - project: template-infra
    config: dev
    path: infra
```

Then the commands are:

```bash
cd infra/bootstrap
doppler run -- terraform init
doppler run -- terraform apply
terraform output
```

I ran this against a real Cloudflare account and it created the bucket `template-terraform-state`. If `apply` answers 403 "Authentication error", the token is valid but lacks the Account → Workers R2 Storage → Edit permission or the right account scope. I ran `pnpm secrets:setup` with this file: `doppler configure` reports project `template` at the repo root and `template-infra` inside `infra`. The local `terraform.tfstate` that this creates holds the bucket's name and ID, no secrets. It is git-ignored. Keep a copy somewhere safe, and if you lose it, `terraform import` brings the bucket back.

## Step 3: One folder per environment, one state file each

Each environment folder points at the bucket and keeps its own state file. This is `infra/envs/dev/main.tf`:

```hcl
terraform {
  required_version = ">= 1.10"

  backend "s3" {
    key    = "envs/dev/terraform.tfstate"
    region = "auto"

    # R2 is S3-compatible but is not AWS: skip the checks that call AWS-only APIs.
    skip_credentials_validation = true
    skip_region_validation      = true
    skip_requesting_account_id  = true
    skip_metadata_api_check     = true
    skip_s3_checksum            = true

    # Lock with a file in the bucket instead of DynamoDB.
    use_lockfile = true
  }
}

module "environment" {
  source = "../../modules/environment"

  project     = "template"
  environment = "dev"
}
```

R2 names its region `auto`. The `skip_*` settings come from Terraform's S3 backend docs, which mark them as useful for S3 APIs that are not AWS ([Terraform: S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3)), and Cloudflare's own example for the AWS provider sets the first three ([Cloudflare: R2 with the AWS provider](https://developers.cloudflare.com/r2/examples/terraform-aws/)).

**Why the bucket is not in this file.** A backend block cannot use variables. So the fixed settings live in the file, and the two environment-specific values, the bucket name and the endpoint, go in a git-ignored `backend.hcl` that you fill from `terraform output`:

```hcl
bucket = "your-state-bucket"

endpoints = {
  s3 = "https://<account-id>.r2.cloudflarestorage.com"
}
```

```bash
cd infra/envs/dev
doppler run -- terraform init -backend-config=../backend.hcl
doppler run -- terraform plan
```

### Locking

`use_lockfile = true` stores a `.tflock` object next to the state, so two people (or a person and a CI job) cannot apply at once. DynamoDB-based locking is deprecated, and the lock file needs `GetObject`, `PutObject` and `DeleteObject` on that key ([Terraform: S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3)). R2 supports conditional writes with `If-None-Match` on `PutObject`, which a create-only lock needs ([R2: conditional operations](https://developers.cloudflare.com/r2/api/s3/conditional-operations/)). I did not confirm that Terraform's lock uses that header, or that locking holds on R2. TODO(verify): start two `terraform plan` runs against one environment and see what the second one says.

### Why directories and not workspaces

Terraform workspaces give you several states from one folder. We use one folder per environment instead. Production will get resources the others do not, and in a folder that is just a file. With workspaces it becomes a condition on `terraform.workspace`. A wrong `cd` is also easier to notice than a wrong `terraform workspace select`. The price is three small, similar `main.tf` files. With only a backend key and an environment name differing, I accept that until they actually diverge. The decision is in [ADR-0008](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.5.1/docs/adr/0008-terraform-with-state-in-cloudflare-r2.md).

## Step 4: CI without credentials

CI gets its own job. It needs no Cloudflare access, because every check here works offline:

```yaml
terraform:
  runs-on: ubuntu-latest
  defaults:
    run:
      working-directory: infra
  steps:
    - uses: actions/checkout@v7
    - uses: hashicorp/setup-terraform@v4
      with:
        terraform_version: 1.17.3
        terraform_wrapper: false
    - run: terraform fmt -check -recursive
    - name: Test the environment module
      working-directory: infra/modules/environment
      run: |
        terraform init -backend=false -input=false
        terraform validate
        terraform test
```

`terraform_wrapper: false` turns off a wrapper that the action installs by default to expose each command's output to later steps. We do not need that, and without it the plain `terraform` exit codes and output are unchanged ([setup-terraform](https://github.com/hashicorp/setup-terraform)). The job also validates each environment folder and the bootstrap layer with `init -backend=false`, which needs no backend credentials.

Nothing in this job runs `plan` or `apply`. Those need credentials and change real things, so they stay on your machine. The rest of the series keeps it that way: part 7 deploys the app from CI, not the infrastructure.

## Swap it

| Layer | Used here | Alternatives | Effort to change |
| --- | --- | --- | --- |
| IaC tool | Terraform | OpenTofu, Pulumi | OpenTofu: minutes (rename the command, re-run `init`). Pulumi: about a day. |
| State store | Cloudflare R2 | AWS S3, GCS, HCP Terraform | Edit the backend block in three files, then `terraform init -migrate-state`. Under an hour. |
| Environments | One folder each | Workspaces | An afternoon, and you need conditionals for anything that differs. |

The notes are in [`docs/swapping/infrastructure-as-code.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.5.1/docs/swapping/infrastructure-as-code.md).

## What I would do differently

First, none of the HCL in this post has been run where I wrote it. I wrote it from the documentation, and the template's CI is the first real check. That is the biggest gap in this part, and the draft notes list it. Expect to correct small things when `terraform fmt` and `validate` have had their say.

Second, the state lock is untested. For one person the risk is small, but a state lock that does not lock is worse than none, because you believe in it. I would test it before relying on it. Related, and easy to confuse with it: the dependency lock file `.terraform.lock.hcl` was missing from v0.5.0, because `terraform init` needs the provider registry and I had not run it. v0.5.1 adds it for `infra/bootstrap` (and empty ones for the environments, which gain entries when they get providers).

Third, the bootstrap state file is a loose end: a file on one machine that matters. A cleaner version moves it into the bucket after creation, with `terraform init -migrate-state`. I left it out to keep the first step small, and I would add it once the rest works.

## Try it

```bash
git clone --branch v0.5.1 https://github.com/sonalip9/fullstack-monorepo-template.git
cd fullstack-monorepo-template/infra/modules/environment
terraform init -backend=false
terraform test
```

If you started your own project from the template, compare your repo against the tag with `git diff v0.4.0 v0.5.1`.

## What is next

The environment module so far only names things. In part 6 it gets a real resource: a Neon project per environment, so one `terraform apply` per environment replaces most of the clicking from part 3. The Render services go in a Blueprint file instead, and Doppler stays outside Terraform; part 6 explains both.

## References

**Official documentation**

- Terraform: [S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3), [tests](https://developer.hashicorp.com/terraform/language/tests), [input variable validation](https://developer.hashicorp.com/terraform/language/values/variables#custom-validation-rules)
- Cloudflare: [R2 pricing](https://developers.cloudflare.com/r2/pricing/), [R2 API tokens](https://developers.cloudflare.com/r2/api/tokens/), [R2 with the AWS provider in Terraform](https://developers.cloudflare.com/r2/examples/terraform-aws/), [R2 conditional operations](https://developers.cloudflare.com/r2/api/s3/conditional-operations/), [`cloudflare_r2_bucket`](https://github.com/cloudflare/terraform-provider-cloudflare/blob/main/docs/resources/r2_bucket.md)
- GitHub Actions: [`hashicorp/setup-terraform`](https://github.com/hashicorp/setup-terraform)
- OpenTofu: [opentofu.org](https://opentofu.org/)

**Template files at `v0.5.1`**

- Module: [`infra/modules/environment`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.5.1/infra/modules/environment)
- Bootstrap: [`infra/bootstrap`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.5.1/infra/bootstrap)
- Environments: [`infra/envs`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.5.1/infra/envs)
- Guide and decisions: [`infra/README.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.5.1/infra/README.md), [ADR-0008](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.5.1/docs/adr/0008-terraform-with-state-in-cloudflare-r2.md), [`docs/swapping/infrastructure-as-code.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.5.1/docs/swapping/infrastructure-as-code.md)
