---
title: "CI/CD for a side project: staging after green checks, production by hand, and a way back"
subtitle: "Deploy staging from GitHub Actions only after the checks pass, release production with a button and a gate, run migrations before every deploy, and roll back without panic."
seoTitle: "GitHub Actions to Render: staging deploys, manual production release, rollback"
slug: "github-actions-render-staging-production-rollback"
series: "fullstack-monorepo"
seriesPart: 7
templateTag: "v0.7.0"
tags: ["github-actions", "cicd", "render", "devops", "postgres", "monorepo"]
cover: "assets/cover.png"
status: draft
hashnodeUrl: ""
publishedAt: ""
---

<!-- DRAFT NOTES (delete before publishing)
- NOT RUN ON GITHUB OR RENDER: the workflows were not run, actionlint was not available, and no Render account was used. The deploy script's logic and request shapes ARE covered by 16 passing tests against a fake fetch (run with `pnpm test:scripts`). The Render create-deploy and rollback response bodies are not documented, so the script assumes `id` and `status`. Run staging once and a production release plus a rollback once, then fix this post to match. Search for TODO(verify).
- GitHub: required reviewers on environments are documented as public-repo-only on Free/Pro/Team. The template repo is public; check your own setup.
- Today (2026-12-03) workflow_run was NOT used; staging deploys from a job in ci.yml.
-->

## In short

- Parts 5 and 6 created the infrastructure. This part ships code to it. GitHub Actions deploys staging after a push to `main`, but only once the checks pass. Production is a manual workflow that takes a tag and refuses to deploy a commit that did not pass CI.
- Database migrations run when the service starts, ahead of the API, so a broken migration stops the release before it goes live.
- All the calls to Render's API live in one small script with its own tests, and the workflows only call it.
- A rollback is a button too, and the post is honest about what it does not undo: your database.
- The code for this post is tagged [`v0.7.0`](https://github.com/sonalip9/fullstack-monorepo-template/tree/v0.7.0).

## How this series works

This is part 7 of a series on building a fullstack TypeScript monorepo in your own repo, layer by layer. A public template repo holds the finished result of each part, and each part ends at a git tag. Parts 1 to 4 built the app, the API, two frontends, a database and secrets handling. Parts 5 and 6 made Terraform create a Neon project and a Render service per environment. This is the last part of the core series.

## What you will have at the end

Code now reaches staging by itself and production only on purpose. A push to `main` deploys staging after the checks pass. Production is a manual, gated workflow that deploys a tagged commit, and a second manual workflow rolls it back.

| Environment | Trigger | Gate |
| --- | --- | --- |
| Staging | Push to `main` | `check` and `terraform` jobs pass |
| Production | **Release to production**, run by hand | Green `check` for that commit, optional reviewer |

Here is the finished state, as far as you can check it without a Render account. Clone the tag and run the checks:

```bash
git clone --branch v0.7.0 https://github.com/sonalip9/fullstack-monorepo-template.git
cd fullstack-monorepo-template
pnpm install
pnpm test:scripts   # the deploy script's tests, against a fake Render API
pnpm check
```

The workflows run against your own Render services, so they are not part of this check. "One-time setup" below lists what to configure. This is how code reaches each environment:

<!-- Hashnode: upload assets/release-flow-part-7.png in the editor; it gives you a CDN URL to use instead of the relative path below. -->
![How code reaches staging and production: a push to main runs ci.yml (check and terraform), and when it is green the deploy-staging job deploys the Render API. A tag such as v0.7.1 plus the manual, gated Release to production workflow deploys that commit to production if CI was green for it. Both deploys run prisma migrate deploy as the pre-deploy step before the new version is live. A manual Roll back production workflow handles the case where something is wrong.](assets/release-flow-part-7.png)

## What you need

| Tool | Version or plan |
| --- | --- |
| GitHub | A repository with Actions. Required reviewers on an environment are documented for public repositories on the Free plan ([docs](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)). |
| Render | The two services from part 6. The API key is created in the dashboard account settings (a dashboard step). |
| Node | 24.15.0 or newer, for the deploy script (it uses the built-in `fetch`) |

### Options for deploying

| Option | Pick it when | Notes |
| --- | --- | --- |
| GitHub Actions calling the Render API (used here) | You want staging gated on CI and production gated on you. | One script, tested. You own the polling. |
| Render auto-deploy | You want zero setup. | Deploys without waiting for CI. Render's API lists a `checksPass` trigger ([update service](https://api-docs.render.com/reference/update-service)), which I did not try. |
| Render deploy hooks | You want one secret URL. | Deploys the branch head only. |
| Deploy on every GitHub release | You want traceability. | Creating a release then deploys to production without a second look. |

## Step 1: Take deploys away from Render

Render can deploy a service on every push. That has a flaw: Render does not wait for your tests, so a commit that fails CI would still reach staging. The Blueprint from part 6 therefore turns Render's auto-deploy off for both services, and GitHub Actions starts every deploy:

```yaml
# render.yaml
# Render never deploys on its own. GitHub Actions starts every deploy, after the checks pass.
autoDeployTrigger: "off"
```

The workflows need each service's ID. It starts with `srv-` and is in the service's URL in the Render dashboard.

When auto-deploy is off, you start a deploy through the API, and Render's docs say you can ask for a specific commit ([create deploy](https://api-docs.render.com/reference/create-deploy)): `POST /v1/services/{serviceId}/deploys` with a `commitId`. Without it Render deploys the latest commit on the connected branch. For production we always pass the commit.

## Step 2: One small script for every Render call

Workflows are hard to test, and a workflow full of `curl` commands is worse. So the Render calls live in [`scripts/render-deploy.mjs`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.7.0/scripts/render-deploy.mjs), and the workflows only run it:

```bash
node scripts/render-deploy.mjs deploy <commit-sha>
node scripts/render-deploy.mjs rollback [deploy-id]
```

We wrote the tests first, with Node's built-in test runner and a fake `fetch`. The tests describe the contract from Render's documentation: which URL, which method, which header, which body. This one checks a deploy request:

```js
it('starts a deploy of one commit with the bearer token', async () => {
  const { fetch, calls } = fakeFetch([{ status: 201, body: { id: 'dep-1', status: 'created' } }]);
  const client = createRenderClient({ apiKey: 'k', serviceId: 'srv-1', fetch });

  const deploy = await client.startDeploy('abc123');

  assert.equal(deploy.id, 'dep-1');
  assert.equal(calls[0].url, 'https://api.render.com/v1/services/srv-1/deploys');
  assert.equal(calls[0].init.headers.Authorization, 'Bearer k');
  assert.deepEqual(JSON.parse(calls[0].init.body), { commitId: 'abc123' });
});
```

The script also decides what a deploy status means. Render's API lists eleven statuses ([list deploys](https://api-docs.render.com/reference/list-deploys)), and the script sorts them into three outcomes and refuses to guess about one it does not know:

```js
export function deployOutcome(status) {
  if (status === 'live') return 'success';
  if (PENDING.has(status)) return 'pending';
  if (FAILED.has(status)) return 'failure';
  throw new Error(`Unknown Render deploy status: ${status}`);
}
```

`deactivated` counts as a failure while we wait, because it means a newer deploy replaced ours before it went live. `pre_deploy_failed` is what a paid instance reports when a pre-deploy migration breaks. On the free plan the migration runs in the start command, so I expect `update_failed` instead (TODO(verify): break a migration on purpose and read the status). Either way the deploy fails and the old version keeps serving.

Run the 16 tests with `pnpm test:scripts`. The key never appears in an error message, and a test checks that too. TODO(verify): Render's reference does not show the response bodies of "create deploy" and "rollback", so the script assumes an `id` and a `status` field, like the deploy objects it does document. Check against a real call.

## Step 3: Migrations on every start

You already saw the line in part 6. The Render service runs the migrations as part of its start command:

```yaml
startCommand: pnpm --filter @template/api db:deploy && node apps/api/dist/main.js
```

`db:deploy` is `prisma migrate deploy` from part 3: it only applies committed migrations, and it takes a Postgres advisory lock, so running it twice is safe. If it fails, the command exits before the API starts, the new version never goes live, and Render keeps serving the old one. So the order of a release is build, migrate, switch, and if the migration fails, nobody sees the new version.

Render's pre-deploy command would do the same job before the start, but it is documented as available for paid services only, and part 6 uses the free plan ([Render: deploys](https://render.com/docs/deploys#pre-deploy-command)). The cost of migrate-on-start is that every restart re-runs `db:deploy` and waits for it. If you move to a paid instance, move the command to `preDeployCommand`.

## Step 4: Staging after the checks

Staging is a job in the same workflow as the checks, so it can wait for them:

```yaml
deploy-staging:
  needs: [check, terraform]
  if: github.event_name == 'push' && github.ref == 'refs/heads/main'
  runs-on: ubuntu-latest
  environment: staging
  concurrency:
    group: deploy-staging
    cancel-in-progress: false
  steps:
    - uses: actions/checkout@v7
    - uses: actions/setup-node@v7
      with:
        node-version-file: .node-version
    - name: Deploy and wait until live
      env:
        RENDER_API_KEY: ${{ secrets.RENDER_API_KEY }}
        RENDER_SERVICE_ID: ${{ vars.RENDER_SERVICE_ID }}
      run: |
        if [ -z "$RENDER_SERVICE_ID" ]; then
          echo "::notice::No RENDER_SERVICE_ID in the staging environment, so there is nothing to deploy."
          exit 0
        fi
        node scripts/render-deploy.mjs deploy "$GITHUB_SHA"
```

`needs` is what makes it wait. The job never runs on a pull request, and never if a check failed. The `environment: staging` line gives the job access to that environment's secret (`RENDER_API_KEY`) and variable (`RENDER_SERVICE_ID`). Without the service ID the job prints a notice and stops, so someone who forks the template without Render keeps a green pipeline. Production has no such escape: a missing ID there should fail loudly.

I used a job in the same workflow instead of a separate `workflow_run` workflow, because it needs nothing else to know the result of the checks.

A note on `concurrency`: GitHub's docs say that by default only one run can be pending in a group, and a newer pending run replaces an older one ([concurrency](https://docs.github.com/en/actions/concepts/workflows-and-actions/concurrency)). `cancel-in-progress: false` stops a deploy that is already running from being cancelled. For staging, the newest commit winning is what we want.

## Step 5: Production by hand, with a gate

Production is a separate workflow with a manual trigger. The input is a tag or a commit:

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

We tested the `jq` expression on sample data: it picks the latest run named `check`, so a re-run that passed wins over an earlier failure, and an empty list gives `null`, which is not `success` and so stops the release. The gate fails closed. If you rename the CI job, it refuses to deploy until you update the name.

The job runs in the `production` environment. In that environment you can require a reviewer, so a release needs a second click. GitHub documents required reviewers as available for public repositories on the Free, Pro and Team plans, and environments for private repositories need a paid plan. If yours is private on the Free plan, the workflow still runs but nobody has to approve it. The permissions are minimal: `contents: read` to check out and `checks: read` to read the check runs. Once you name any permission, every other one is set to none ([GITHUB_TOKEN](https://docs.github.com/en/actions/concepts/security/github_token)).

The last step runs the script with the SHA, which starts the deploy and waits until it is live. TODO(verify): run this once against a real production service, and note what the Render dashboard shows.

### Why tags and not "latest main"

You tag on your own machine (`git tag v0.7.1 && git push origin v0.7.1`), and the workflow takes the tag as input. That keeps the release decision with you, and the SHA in the logs tells you exactly what is running. The template does not create tags or GitHub releases from CI. Creating a tag should not, by itself, put code in production.

## Step 6: Rolling back

A second manual workflow calls Render's rollback endpoint. Render's docs say it takes the ID of the deploy to roll back to ([rollback](https://api-docs.render.com/reference/rollback-deploy)). With no input, the script picks the deploy that was live before the current one. That choice is a tested function:

```js
export function pickRollbackTarget(deploys) {
  const items = deploys.map((entry) => entry.deploy);
  const liveIndex = items.findIndex((deploy) => deploy.status === 'live');
  if (liveIndex === -1) throw new Error('No live deploy found, so there is nothing to roll back from.');
  const previous = items.slice(liveIndex + 1).find((deploy) => deploy.status === 'deactivated');
  if (!previous) throw new Error('No earlier deploy to roll back to in the most recent deploys.');
  return previous.id;
}
```

It skips failed deploys and only returns one that was live before, which Render marks as `deactivated`. It never guesses: when there is nothing to go back to, it stops.

Three limits, all from Render's documentation ([rollbacks](https://render.com/docs/rollbacks)): a rollback only works while the old build artifact still exists, and Render keeps a fixed number of them per plan; disks cannot be rolled back; and a rollback through the API does not turn auto-deploy off. The last one does not matter here, because auto-deploy is already off.

### What a rollback does not undo

Render's rollback pages do not mention the database. I read that as: the code goes back and the schema stays where it is. That is an inference, so treat it as one. It has a practical rule that I now apply to every migration: **make it work with the previous release.**

- To remove a column, first release code that stops using it, then drop it in the next release.
- To rename one, add the new column, copy the data, switch the code, and drop the old one in a later release.
- If a migration itself was wrong, fix it forward with a new migration and a new release.

This is the "expand and contract" pattern, and it is the one rule that makes the rollback button safe. The runbook in [`docs/releasing.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.7.0/docs/releasing.md) says it too.

## One-time setup

The part that is not code, per environment. Everything is a command except creating the Render API key:

1. **Dashboard step:** create a Render API key (Render, Account settings, API Keys). It is the `RENDER_API_KEY` secret below.
2. Create the GitHub environments, and add the secret and the variable to each (`gh` prompts for the secret's value, so it stays out of your shell history):

```bash
REPO=<you>/<repo>
for env in staging production; do
  gh api -X PUT "repos/$REPO/environments/$env" --silent
  gh secret set RENDER_API_KEY --env "$env" --repo "$REPO"
done
gh variable set RENDER_SERVICE_ID --env staging --repo "$REPO" --body <staging service id>
gh variable set RENDER_SERVICE_ID --env production --repo "$REPO" --body <production service id>
```

The service IDs start with `srv-`. `render services --output json` lists them (part 6).

3. On `production`, require yourself as a reviewer if your plan allows it:

```bash
UID_=$(gh api user --jq .id)
gh api -X PUT "repos/$REPO/environments/production" --input - <<JSON
{"reviewers":[{"type":"User","id":$UID_}]}
JSON
```

TODO(verify): I did not run these `gh` commands against a real repository.

## Swap it

| Layer | Used here | Alternatives | Effort to change |
| --- | --- | --- | --- |
| Deploy target | Render, through one script | Fly.io, Railway, Cloud Run | Half a day: rewrite the script's client and the service definition in `render.yaml`. The workflows keep the same commands. |
| CI system | GitHub Actions | GitLab CI, CircleCI | A day. The gate, the two manual workflows and the Postgres service need porting. |
| Release trigger | Manual workflow with a tag | Deploy on every release, Render `checksPass` | Minutes, with less control over production. |

The notes are in [`docs/swapping/ci-cd.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.7.0/docs/swapping/ci-cd.md). The decisions are in [ADR-0010](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.7.0/docs/adr/0010-github-actions-deploys-and-manual-production-releases.md).

## What I would do differently

First, none of these workflows has run on GitHub, and I could not lint them. I tested the part I could: the script, with a fake `fetch` and 16 tests, and the `jq` gate on sample data. The first real staging deploy is where I expect to fix something.

Second, I would add a smoke test after each deploy: call `/health` on the new version and fail the workflow if it does not answer. Render's health check path already guards the switch, so I left it out, but a check that runs from the pipeline tells you the deploy works from the outside.

Third, a rollback with a database behind it is only as safe as your migrations. If I had a team, I would add a CI check that fails on a migration that drops or renames a column in the same release as the code change. Today it is a rule in a document, and a rule in a document is the weakest kind.

## Try it

```bash
git clone --branch v0.7.0 https://github.com/sonalip9/fullstack-monorepo-template.git
cd fullstack-monorepo-template
pnpm install
pnpm test:scripts
```

If you started your own project from the template, compare your repo against the tag with `git diff v0.6.0 v0.7.0`.

## What is next

The core series ends here: a monorepo with an API, two frontends, a database, secrets, infrastructure as code and a pipeline. The optional part 8 would add mobile builds and over-the-air updates, file storage on R2 and authentication, if the series earns it. Beyond that, I plan a separate series on system design.

## References

**Official documentation**

- Render: [API authentication](https://api-docs.render.com/reference/authentication), [create a deploy](https://api-docs.render.com/reference/create-deploy), [list deploys](https://api-docs.render.com/reference/list-deploys), [rollback](https://api-docs.render.com/reference/rollback-deploy), [rollbacks](https://render.com/docs/rollbacks), [deploys and the pre-deploy command](https://render.com/docs/deploys#pre-deploy-command)
- GitHub: [environments for deployment](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments), [workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax), [concurrency](https://docs.github.com/en/actions/concepts/workflows-and-actions/concurrency), [`GITHUB_TOKEN`](https://docs.github.com/en/actions/concepts/security/github_token)
- Node.js: [test runner](https://nodejs.org/api/test.html)
- Prisma: [`migrate deploy`](https://www.prisma.io/docs/orm/migrations/applying-a-migration)

**Template files at `v0.7.0`**

- Script and tests: [`scripts/render-deploy.mjs`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.7.0/scripts/render-deploy.mjs), [`scripts/render-deploy.test.mjs`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.7.0/scripts/render-deploy.test.mjs)
- Workflows: [`ci.yml`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.7.0/.github/workflows/ci.yml), [`release-production.yml`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.7.0/.github/workflows/release-production.yml), [`rollback-production.yml`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.7.0/.github/workflows/rollback-production.yml)
- Runbook and decisions: [`docs/releasing.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.7.0/docs/releasing.md), [ADR-0010](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.7.0/docs/adr/0010-github-actions-deploys-and-manual-production-releases.md), [`docs/swapping/ci-cd.md`](https://github.com/sonalip9/fullstack-monorepo-template/blob/v0.7.0/docs/swapping/ci-cd.md)
