# Series index

Every series and standalone post in this repo, and the rules they share.
Each series has its own plan in `posts/<series>/SERIES.md`. The folder name is the `series:` value in each post's frontmatter.

## Series

| Series | Hashnode series | Code repo | Folder and plan | Template | Status |
|---|---|---|---|---|---|
| `fullstack-monorepo` | Full-Stack Monorepo with TypeScript | `fullstack-monorepo-template`, one tag per post | [`posts/fullstack-monorepo/`](posts/fullstack-monorepo/SERIES.md) | [`templates/fullstack-monorepo.md`](templates/fullstack-monorepo.md) | posts 01 to 07 published (04 to 07 need a sync), 08 is an idea |
| `llm-features-like-software` | Shipping LLM Features Like Software | `ticket-triage-ai` (new, not from the template), one tag per post | [`posts/llm-features-like-software/`](posts/llm-features-like-software/SERIES.md) | [`templates/llm-features-like-software.md`](templates/llm-features-like-software.md) | 5 posts planned, repo not created yet |

To add a series: create `posts/<series>/` with a `SERIES.md` and `templates/<series>.md`, then add a row here. Do not copy the status values below; link to them.

## Standalone posts

Posts that belong to no series live in `posts/standalone/<slug>/` (`index.md` and `assets/`), with no number. Start from the nearest series template without the series parts, and leave `series`, `seriesPart` and `templateTag` out of the frontmatter. Add a row when the post is started.

| Post | Folder | Status | Hashnode URL |
|---|---|---|---|
| none yet | | | |

## Status values

In order. A post's frontmatter `status` and its row in a series plan (or the table above) must agree.

| Status | Meaning | Moves on when |
|---|---|---|
| `idea` | A topic we might write. | It gets a row in the plan and a template tag number. |
| `planned` | In the plan, template work not done. | The template tag exists. |
| `draft-ready` | The template tag exists and the outline matches it. | Writing starts. |
| `draft` | Being written; DRAFT NOTES and `TODO(verify)` markers are allowed. | The text is complete. |
| `review` | Complete; Sonali is reviewing it, and commands, links and facts are being checked. | Review comments are resolved. |
| `ready` | Passes the template's checklist: DRAFT NOTES deleted, no `TODO(verify)` or draft mentions, SEO title 60 characters or fewer, images uploaded. Nothing left but pasting into Hashnode. | It is live on Hashnode. |
| `published` | Live on Hashnode, `hashnodeUrl` and `publishedAt` filled in, and the backup matches the live text. | The live post or the backup changes. |
| `needs-sync` | Live, but the backup and Hashnode differ (a fix not yet applied on one side). | Both match again, then back to `published`. |

## Options to cover per layer

Moved: see [`posts/fullstack-monorepo/SERIES.md`](posts/fullstack-monorepo/SERIES.md#options-to-cover-per-layer). (Kept as a heading because the template repo's ADRs link to this file.)

## Ideas not yet in a series

- System design posts: a separate series, to be planned once the fullstack series is published.
