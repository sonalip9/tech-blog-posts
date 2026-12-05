---
title: ""
subtitle: ""
slug: ""
series: "fullstack-monorepo"
seriesPart: 0
templateTag: "v0.0.0"
tags: []
cover: ""
status: draft # idea | planned | draft-ready | draft | review | published
hashnodeUrl: ""
publishedAt: ""
---

<!-- One sentence: what the reader will have working at the end. -->

## What you will have at the end

<!-- Structure, in this order (post 1 is the model):
1. One paragraph: what the finished state is and why it is shaped that way. No commands.
2. The commands to get that state: `git clone --branch vX.Y.Z ...`, `cd`, `pnpm install`, then run it.
3. The checks that prove it works (curl, the page to open, `pnpm check`), with expected output.
4. Then the diagram or table of the end state.
Setup of accounts and CLIs (Doppler, Neon, ...) belongs in the steps, not here. -->

## Prerequisites

<!-- Tools and accounts, with versions. Mark which ones are free. -->

## Step 1: ...

<!-- One concern per step. Each step ends with a command the reader can run to check it worked. -->

## Options and how to swap

<!-- Repeat this block for every third-party library adopted in this post. -->

### Options for <layer>

| Option | Pick it when | Notes |
|---|---|---|
| <default> (used here) | | |
| <alternative> | | |
| <alternative> | | |

### The seam

<!-- The interface the app imports, using project-owned names and types. Only one adapter folder
imports the library. Show the interface and the adapter side by side. -->

### How to swap

<!-- Which folder to rewrite, what stays untouched, rough size of the change.
Link to docs/swapping/<topic>.md in the template repo at this post's tag. -->

## What is next

<!-- One paragraph teaser for the next post in the series. -->

---

## Checklist before publishing

- [ ] Every command and snippet was run against the template tag in `templateTag`
- [ ] Versions mentioned match the template's lockfile
- [ ] Options table checked for current pricing and free tiers
- [ ] Each adopted library has a seam, a lint rule and a swap note
- [ ] No secrets, resource IDs or private repo links
- [ ] Code blocks have a language tag; diagrams are PNG images rendered from SVG (no `mermaid` blocks: Hashnode does not render them)
- [ ] Images have alt text and live in `assets/`
- [ ] "What you will have at the end" follows the template: paragraph, clone commands, checks, then the diagram
- [ ] Frontmatter filled in, `status` updated, `SERIES.md` row updated
