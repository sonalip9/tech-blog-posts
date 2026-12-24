---
title: "CI/CD for a side project: staging after green checks, production by hand, and a way back"
subtitle: "Let Render deploy staging only after the GitHub checks pass, release production by hand with the Render CLI, run migrations before every deploy goes live, and roll back without panic."
seoTitle: "GitHub Actions to Render: gated deploys, releases, rollback"
slug: "ci-cd-for-a-side-project-staging-after-green-checks-production-by-hand-and-a-way-back"
series: "fullstack-monorepo"
seriesPart: 7
templateTag: "v0.7.0"
tags: ["github-actions", "cicd", "render", "devops", "postgres", "monorepo"]
cover: "assets/cover.png"
status: needs-sync
hashnodeUrl: "https://sonaliparekh.hashnode.dev/ci-cd-for-a-side-project-staging-after-green-checks-production-by-hand-and-a-way-back"
publishedAt: "2026-12-08"
---

## In short

- Parts 5 and 6 created the infrastructure. This part ships code to it. Render deploys staging after a push to `main`, but only once every GitHub check passes. Production is a manual GitHub Actions workflow that takes a tag and refuses to deploy a commit that did not pass CI.
- Database migrations run when the service starts, ahead of the API, so a broken migration stops the release before it goes live.
- No deploy code to maintain: staging uses Render's own "after CI checks pass" trigger, and production uses the Render CLI.
- A rollback is a release of the previous tag, and the post is honest about what it does not undo: your database.
- The code for this post is tagged [`v0.7.0`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.7.0).

## How this series works

This is part 7 of a series on building a fullstack TypeScript monorepo in your own repo, layer by layer. A public template repo holds the finished result of each part, and each part ends at a git tag. Parts 1 to 4 built the app, the API, two frontends, a database and secrets handling. Part 5 made Terraform create the state bucket, and part 6 a Neon project per environment and a Render Blueprint. This is the last part of the core series.

## What you will have at the end

Code now reaches staging by itself and production only on purpose. A push to `main` deploys staging after the checks pass. Production is a manual, gated workflow that deploys a tagged commit.

| Environment | Trigger | Gate |
| --- | --- | --- |
| Staging | Push to `main` | Render waits until every GitHub check passes |
| Production | **Release to production**, run by hand | Green `check` for that commit, optional reviewer |

Here is the finished state, as far as you can check it without a Render account. Clone the tag and run the checks:

```bash
git clone --branch v0.7.0 https://github.com/sonalip9/fullstack-monorepo-template.git
cd fullstack-monorepo-template
pnpm install
pnpm check
```

The deploys run against your own Render services, so they are not part of this check. "One-time setup" below lists what to configure. This is how code reaches each environment:

<!-- Hashnode: upload assets/release-flow-part-7.png in the editor; it gives you a CDN URL to use instead of the relative path below. -->
![How code reaches staging and production: a push to main runs ci.yml (check and terraform), and when every check is green Render deploys staging by itself (checksPass). A tag such as v0.7.1 plus the manual, gated Release to production workflow runs render deploys create for that commit if CI was green for it. Both deploys run prisma migrate deploy in the start command before the new version is live. If something is wrong, you release the previous tag again or use Render's Rollback button.](assets/release-flow-part-7.png)

## What you need

| Tool | Version or plan |
| --- | --- |
| GitHub | A repository with Actions. Required reviewers on an environment are documented for public repositories on the Free plan ([docs](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)). |
| Render | The two services from part 6, on the free plan. |
| CLIs | `gh` for the setup. The workflow installs the [Render CLI](https://render.com/docs/cli) itself, pinned to 2.41.1. |

### The steps that need a dashboard

Everything else in this part is a command or a file. Two steps are not, and I mark each one **Dashboard step** where it comes up:

1. Create a Render API key (Render, Account settings, API Keys), for the production workflow.
2. Optional: roll back with Render's **Rollback** button, which is faster than a new release.

### Options for deploying

| Option | Pick it when | Notes |
| --- | --- | --- |
| Render's "after CI checks pass" for staging, the Render CLI for production (used here) | You want staging gated on CI and production gated on you. | No deploy code in the repo. |
| A CI job calling the Render API through your own script | You need logic the CLI does not have. | You own an API client and its tests. My first draft did this. |
| Render auto-deploy on every commit | You want zero setup. | Deploys without waiting for CI. |
| Render deploy hooks | You want one secret URL. | Deploys the branch head only. |
| Deploy on every GitHub release | You want traceability. | Creating a release then deploys to production without a second look. |

## Step 1: Let Render wait for the checks

Render's default deploys a service on every push. That has a flaw: it does not wait for your tests, so a commit that fails CI would still reach staging. Render has a setting for exactly this, "After CI Checks Pass", and the Blueprint from part 6 sets it for staging ([Blueprint spec](https://render.com/docs/blueprint-spec)):

```yaml
# render.yaml, staging service
# Render deploys each push to main only after every GitHub check passes (see docs/releasing.md).
autoDeployTrigger: checksPass
```

Render's docs spell out what "pass" means ([Render: deploys](https://render.com/docs/deploys)): every check on the commit must end as `success`, `neutral` or `skipped`. If one fails, or Render sees no checks at all, it does not deploy. Our checks are the `check` and `terraform` jobs in `ci.yml`, so there is no deploy job in CI and no Render key in GitHub for staging.

One interaction is worth knowing. `ci.yml` cancels an older run on the same branch when a newer push arrives. The cancelled run's checks are not green, so Render skips that commit and deploys the newer one, which is what you want.

Production keeps `autoDeployTrigger: "off"`. Render's docs recommend turning auto-deploy off when you deploy specific commits, and production only deploys the commit you name.

## Step 2: Migrations on every start

You already saw the line in part 6. The Render service runs the migrations as part of its start command:

```yaml
startCommand: pnpm --filter @template/api db:deploy && node apps/api/dist/main.js
```

`db:deploy` is `prisma migrate deploy` from part 3: it only applies committed migrations, and it takes a Postgres advisory lock, so running it twice is safe. If it fails, the command exits before the API starts, the new version never goes live, and Render keeps serving the old one. So the order of a release is build, migrate, switch, and if the migration fails, nobody sees the new version. I have not yet broken a migration on purpose to see which deploy status Render shows.

Render's pre-deploy command would do the same job before the start, but Render skips it on the free plan, which part 6 uses ([Render: deploys](https://render.com/docs/deploys#pre-deploy-command)). The cost of migrate-on-start is that every restart re-runs `db:deploy` and waits for it. If you move to a paid instance, move the command to `preDeployCommand`.

## Step 3: Production by hand, with the Render CLI

Production is a GitHub Actions workflow with a manual trigger. The input is a tag or a commit:

```yaml
on:
  workflow_dispatch:
    inputs:
      ref:
        description: Tag or commit SHA to deploy, for example v0.7.0
        required: true
        type: string
```

The first step after checkout turns the ref into a commit SHA. The second is the gate. It asks GitHub for the check runs of that exact commit and refuses to continue unless the `check` job succeeded:

```yaml
- name: Require a green CI run for this commit
  env:
    GH_TOKEN: ${{ github.token }}
    SHA: ${{ steps.commit.outputs.sha }}
  run: |
    conclusion=$(gh api "repos/${{ github.repository }}/commits/$SHA/check-runs?per_page=100" \
      --jq '[.check_runs[] | select(.name == "check")] | sort_by(.started_at) | last | .conclusion')
    if [ "$conclusion" != "success" ]; then
      echo "The CI job 'check' did not succeed for $SHA (result: ${conclusion:-none})."
      exit 1
    fi
```

It picks the latest run named `check`, so a re-run that passed wins over an earlier failure. A commit with no such run gives `null`, which is not `success`, so the release stops. I ran the line against the template's own green commit and it printed `success`. The gate fails closed: if you rename the CI job, it refuses to deploy until you update the name.

Then the workflow installs the Render CLI and deploys. Render's [CLI docs](https://render.com/docs/cli) describe the flags: `--commit` deploys one commit, `--wait` blocks until the deploy finishes and exits non-zero if it fails, and `--confirm` and `--output json` keep it non-interactive. The CLI reads the `RENDER_API_KEY` environment variable. The install pins a version and checks the download against the SHA-256 in that release's checksum file:

```yaml
env:
  RENDER_CLI_VERSION: 2.41.1
  RENDER_CLI_SHA256: 09b2cc310498335dac4456ed1ea4db74e04e19f128cf8dc6899d07a731685b66
# ...
- name: Install the Render CLI
  run: |
    zip="cli_${RENDER_CLI_VERSION}_linux_amd64.zip"
    curl -fsSL -o "$RUNNER_TEMP/$zip" "https://github.com/render-oss/cli/releases/download/v${RENDER_CLI_VERSION}/$zip"
    echo "$RENDER_CLI_SHA256  $RUNNER_TEMP/$zip" | sha256sum --check
    unzip -q "$RUNNER_TEMP/$zip" -d "$RUNNER_TEMP/render-cli"
    sudo install "$RUNNER_TEMP/render-cli/cli_v${RENDER_CLI_VERSION}" /usr/local/bin/render
    render --version
- name: Deploy and wait until live
  env:
    CI: true
    RENDER_API_KEY: ${{ secrets.RENDER_API_KEY }}
    RENDER_SERVICE_ID: ${{ vars.RENDER_SERVICE_ID }}
  run: render deploys create "$RENDER_SERVICE_ID" --commit "${{ steps.commit.outputs.sha }}" --wait --confirm --output json
```

To upgrade the CLI, change the version and the checksum together.

The job runs in the `production` environment. In that environment you can require a reviewer, so a release needs a second click. GitHub documents required reviewers as available for public repositories on the Free, Pro and Team plans, and environments for private repositories need a paid plan. If yours is private on the Free plan, the workflow still runs but nobody has to approve it. The permissions are minimal: `contents: read` to check out and `checks: read` to read the check runs. Once you name any permission, every other one is set to none ([GITHUB_TOKEN](https://docs.github.com/en/actions/concepts/security/github_token)). A `concurrency` group with `cancel-in-progress: false` keeps a second release from cancelling one that is running ([concurrency](https://docs.github.com/en/actions/concepts/workflows-and-actions/concurrency)).

I have since run this workflow against a real production service, on a copy of the template: with a required reviewer approving, it deployed a tag successfully. Check two values before you start, because a mistake in either is accepted at setup and only matters at the last step. The first cost me two failed runs:

- **An empty or wrong `RENDER_API_KEY`.** `gh secret set` reports success for whatever you give it, including nothing. The CLI then fails with a message telling you to run `render login`, which is not the fix in CI: set the secret again.
- **A wrong `RENDER_SERVICE_ID`.** It must be the whole ID of the production service (the `-prd-` one), not the staging one.

### Why tags and not "latest main"

You tag on your own machine (`git tag v0.7.1 && git push origin v0.7.1`), and start the release with the tag, from the Actions tab or with `gh workflow run release-production.yml -f ref=v0.7.1`. That keeps the release decision with you, and the SHA in the logs tells you exactly what is running. The template does not create tags or GitHub releases from CI. Creating a tag should not, by itself, put code in production.

## Step 4: Rolling back

The Render CLI has no rollback command, so there is no rollback workflow. There are two ways back, and neither needs new code:

- **Release the previous tag.** Run **Release to production** with the older tag. Render builds that commit again, so it takes as long as a release, and the run in Actions records who went back and to what. The start command runs `prisma migrate deploy` again, and Prisma's docs say it does not warn when the database has migrations that the older code does not ([Prisma: development and production](https://www.prisma.io/docs/orm/prisma-migrate/workflows/development-and-production)), so the old version starts.
- **Dashboard step:** on the production service's Deploys page, click **Rollback** on an earlier deploy. It is faster, because Render reuses the old build artifact ([rollbacks](https://render.com/docs/rollbacks)). Render keeps a fixed number of artifacts per plan, so an old deploy may not be available, and disks are not rolled back.

### What a rollback does not undo

Render's rollback page does not mention databases, and releasing an old tag does not touch the schema either. The code goes back and the schema stays where it is. That has a practical rule that I now apply to every migration: **make it work with the previous release.**

- To remove a column, first release code that stops using it, then drop it in the next release.
- To rename one, add the new column, copy the data, switch the code, and drop the old one in a later release.
- If a migration itself was wrong, fix it forward with a new migration and a new release.

This is the "expand and contract" pattern, and it is the one rule that makes going back safe. The runbook in [`docs/releasing.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.7.0/docs/releasing.md) says it too.

## One-time setup

Staging needs nothing: the Blueprint already sets `checksPass`. For production:

1. **Dashboard step:** create a Render API key (Render, Account settings, API Keys). It is the `RENDER_API_KEY` secret below.
2. Find the production service ID. It starts with `srv-`: `render services --output json` lists the services (part 6).
3. Create the `production` GitHub environment with yourself as a required reviewer, then add the secret and the variable. `gh` prompts for the secret's value, so it stays out of your shell history. Check that you pasted something: an empty value is accepted.

```bash
REPO=<you>/<repo>
gh api -X PUT "repos/$REPO/environments/production" \
  -F 'reviewers[][type]=User' -F "reviewers[][id]=$(gh api user --jq .id)" --silent
gh secret set RENDER_API_KEY --env production --repo "$REPO"
gh variable set RENDER_SERVICE_ID --env production --repo "$REPO" --body <production service id>
```

On a private repository on the Free plan, leave out the two `-F` flags: required reviewers are not available there. I have run these commands against a real repository. Staging also depends on the Render GitHub app from part 6: without it, `checksPass` never deploys.

## Swap it

| Layer | Used here | Alternatives | Effort to change |
| --- | --- | --- | --- |
| Deploy target | Render: `checksPass` and the Render CLI | Fly.io, Railway, Cloud Run | A few hours: the service definition and the install and deploy steps of the release workflow. A host that cannot wait for GitHub checks needs a deploy job in `ci.yml`. |
| CI system | GitHub Actions | GitLab CI, CircleCI | A day. The checks, the gate, the release workflow and the Postgres service need porting. |
| Release trigger | Manual workflow with a tag | Deploy on every release | Minutes, with less control over production. |

The notes are in [`docs/swapping/ci-cd.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.7.0/docs/swapping/ci-cd.md). The decisions are in [ADR-0010](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.7.0/docs/adr/0010-render-deploys-staging-after-checks-and-production-by-hand.md).

## What I would do differently

First, I would have read the host's docs before writing code. My first draft had a Render API client of about 120 lines with 16 tests, a deploy job in CI and a rollback workflow. It worked against a fake API, but it guessed at response fields Render does not document, and it rebuilt what Render already ships: a trigger that waits for the checks, and a CLI that deploys a commit and waits. Deleting it removed the riskiest code in this part.

Second, I would add a smoke test after each production release: call `/health` on the new version and fail the workflow if it does not answer. Render's health check path already guards the switch, so I left it out, but a check that runs from the pipeline tells you the deploy works from the outside.

Third, a rollback with a database behind it is only as safe as your migrations. If I had a team, I would add a CI check that fails on a migration that drops or renames a column in the same release as the code change. Today it is a rule in a document, and a rule in a document is the weakest kind.

## Try it

```bash
git clone --branch v0.7.0 https://github.com/sonalip9/fullstack-monorepo-template.git
cd fullstack-monorepo-template
pnpm install
pnpm check
```

If you started your own project from the template, compare your repo against the tag with `git diff v0.6.0 v0.7.0`.

> **Starting your own project?** You can now create one from the latest version of the template:
>
> ```bash
> npm create @sonalip9/fullstack-monorepo@latest my-app
> ```
>
> The latest version may be ahead of this post. To follow along with the code exactly as described here, use the tagged `git clone` command for this post.

## What is next

The core series ends here: a monorepo with an API, two frontends, a database, secrets, infrastructure as code and a pipeline. The optional part 8 would add mobile builds and over-the-air updates, file storage on R2 and authentication, if the series earns it. Beyond that, I plan a separate series on system design.

## References

**Official documentation**

- Render: [Blueprint spec (`autoDeployTrigger`)](https://render.com/docs/blueprint-spec), [deploys, auto-deploy and the pre-deploy command](https://render.com/docs/deploys), [CLI](https://render.com/docs/cli), [rollbacks](https://render.com/docs/rollbacks)
- GitHub: [environments for deployment](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments), [REST API for environments](https://docs.github.com/en/rest/deployments/environments), [workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax), [concurrency](https://docs.github.com/en/actions/concepts/workflows-and-actions/concurrency), [`GITHUB_TOKEN`](https://docs.github.com/en/actions/concepts/security/github_token)
- Prisma: [`migrate deploy` in development and production](https://www.prisma.io/docs/orm/prisma-migrate/workflows/development-and-production)

**Template files at `v0.7.0`**

- Blueprint and workflows: [`render.yaml`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.7.0/render.yaml), [`ci.yml`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.7.0/.github/workflows/ci.yml), [`release-production.yml`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.7.0/.github/workflows/release-production.yml)
- Runbook and decisions: [`docs/releasing.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.7.0/docs/releasing.md), [ADR-0010](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.7.0/docs/adr/0010-render-deploys-staging-after-checks-and-production-by-hand.md), [`docs/swapping/ci-cd.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.7.0/docs/swapping/ci-cd.md)
