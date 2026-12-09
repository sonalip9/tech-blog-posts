# Tech blog posts

Markdown source for the posts on Sonali's Hashnode blog.
This repo is the source of truth for drafts; Hashnode is where posts are published.

Series so far: **Full-Stack Monorepo with TypeScript** (`fullstack-monorepo`), a fullstack TypeScript
monorepo walkthrough that pairs with the public template repo `fullstack-monorepo-template`
(one git tag per post). More series and standalone posts are listed in `SERIES.md`.

## Layout

```
SERIES.md             # index of all series, the shared status values, standalone posts
posts/
  fullstack-monorepo/ # one folder per series, named after the `series:` frontmatter value
    SERIES.md         # this series' plan, posts table and options per layer
    01-monorepo-foundation/
      index.md        # the post
      assets/         # images, diagrams, GIFs used by the post
  standalone/         # posts that belong to no series
    <slug>/           # no number; same index.md + assets/ shape
templates/
  fullstack-monorepo.md  # the fullstack series' post skeleton; one template per series
scripts/
  render-images.mjs   # renders a post's assets/*.svg to PNG
.githooks/
  commit-msg          # enforces Conventional Commits, no dependencies
```

## Workflow

1. Copy the series template (`templates/<series>.md`) to `posts/<series>/NN-short-slug/index.md`. A standalone post goes in `posts/standalone/<slug>/index.md`.
2. Set `status: draft` in the frontmatter and write. Move it to `review` when the text is complete, and to `ready` when it passes the checklist.
3. Follow the rules in `AGENTS.md` (run every command, CLI over dashboard, tool features over hand-written code) and the checklist at the bottom of the template.
4. Verify every command and snippet against the matching tag of the template repo.
5. Publish on Hashnode, then set `status: published` and fill in `hashnodeUrl` and `publishedAt`. If a fix later lands on only one side, set `needs-sync` until Hashnode and the backup match. The statuses are defined in the root `SERIES.md`.
6. Update the row in the series' `SERIES.md` (or the standalone table in the root `SERIES.md`).

Diagrams: Hashnode does not render `mermaid` code blocks. Draw an SVG in `assets/`, render it to PNG with `scripts/render-images.mjs` and embed the PNG. See `AGENTS.md`.

## Commits

Conventional Commits, one module per commit. Scope is the thing you touched.

```
<type>(<scope>): <subject>
```

| Type | Use for |
|---|---|
| `docs` | Writing and editing post content, README, series plan |
| `feat` | A new post file, template, or tooling capability |
| `fix` | Correcting a technical error or broken snippet in a post |
| `chore` | Repo housekeeping, config, hooks |
| `style` | Formatting only, no wording change |
| `refactor` | Restructuring a post without changing its meaning |

Scopes: `post-01`, `post-02`, ... for one post (use the series name, such as `ai-post-01`, when two series share a number); `series`, `templates`, `hooks`, `repo`, `readme`.

Examples:

```
docs(post-01): draft the repo layout section
fix(post-01): correct the turbo.json dependsOn example
feat(templates): add options table section
```

Keep commits small and separate: one section or one concern each. Never mix two posts in one commit.

### Enable the commit hook

Git does not turn hooks on automatically after a clone. Run once:

```bash
git config core.hooksPath .githooks
```

The hook only needs `sh` and `grep`. Merge, revert, fixup and squash messages are allowed through.
