---
title: ""
subtitle: ""
seoTitle: "" # at most 60 characters, so search results show it whole
slug: ""
series: "llm-features-like-software"
seriesPart: 0
repoTag: "post-00" # the tag in ticket-triage-ai that this post describes
tags: []
cover: "assets/cover.png" # 1200px wide or more, rendered from assets/cover.svg
status: draft # idea | planned | draft-ready | draft | review | ready | published | needs-sync (see the root SERIES.md)
hashnodeUrl: ""
publishedAt: ""
---

<!-- DRAFT NOTES (delete before publishing)
- RUNS: each reported run, with date, commit, model IDs and the run record file in the repo.
- NOT MEASURED: what the post does not claim, and why. Each one also has an inline TODO(verify) in the post. Search for TODO(verify).
- PLAN CHANGE vs posts/llm-features-like-software/SERIES.md: what changed from the plan, why, and who decided it on which date. Update the row there too.
- Facts read on <date>: free-tier limits, prices, model versions, tool versions. Re-check before publishing.
-->

## In short

<!-- Four or five bullets: the decision this post is about, the method, the headline number with its eval set size, and what it cost.
The last bullet links the tag:
- The code for this post is tagged [`post-NN`](https://github.com/sonalip9/ticket-triage-ai/tree/post-NN). -->

## The problem

<!-- The decision or risk this post is about, in one or two paragraphs. Say where it sits in the running example (support-ticket triage) and what parts 1 to N-1 established. References to other parts must match what those parts actually say. -->

## The method

<!-- What was done and why. Name the alternatives considered and why they were not used. Show code only where it explains a decision: the port, a scorer, a CI gate. Use the tool's own features, not hand-written replacements. -->

## Results

<!-- A table. Every number comes from a run record in the repo.
State: eval set size and how it was made, models with their pinned IDs, run date, commit.
Say how a reader can tell noise from a real difference (number of cases, repeated runs). -->

| Case | Model or setup | Score | Cases |
| --- | --- | --- | --- |
| <what was measured> | <pinned model ID> | <number> | <n> |

## What it cost

<!-- Tokens, latency (p50 and p95 if measured), failures and rate-limit behaviour.
Free tiers mean little or no spend: also give a computed cost at paid list prices, labelled "computed", with the vendor page linked and the date read. Never present a computed figure as money spent. -->

## What I would do differently

<!-- Two or three honest paragraphs: what was not measured, where the eval set is weak, what you would add with a team. -->

## Reference code

<!-- Links to the files at this post's tag that implement the decisions above (port, adapter, scorers, CI workflow, run records). This is a pointer, not a set of steps to reproduce.
- <Area>: [`<file>`](https://github.com/sonalip9/ticket-triage-ai/blob/post-NN/<path>) -->

## What is next

<!-- One paragraph teaser for the next post, matching what that post actually covers. -->

## References

**Official documentation**

- <Tool>: [<page>](<url>), [<page>](<url>)

---

## Checklist before publishing

- [ ] Every number in the post comes from a run record in the repo at `repoTag`, with the date, commit and pinned model IDs given; nothing estimated or remembered
- [ ] The eval set size and how it was made are stated, and the post says what it does not measure
- [ ] Computed costs are labelled as computed, with the vendor page linked and the date read
- [ ] Free-tier limits and prices were read from the vendor page on a date noted in DRAFT NOTES, and the plan each limit applies to is stated
- [ ] The post uses each tool's own features: no hand-written replacement for something the tool ships, and no workarounds
- [ ] The synthetic data is described as synthetic; no private or customer data
- [ ] No secrets or API keys in code, output or screenshots
- [ ] `seoTitle` is 60 characters or fewer
- [ ] Every link opens: repo links point at this post's tag, doc links are not moved or dead
- [ ] References to other parts match what those parts say
- [ ] Code blocks have a language tag; diagrams are PNG images rendered from SVG (no `mermaid` blocks: Hashnode does not render them)
- [ ] Images have alt text and live in `assets/`, with the Hashnode upload comment above each one:
      `<!-- Hashnode: upload assets/<name>.png in the editor; it gives you a CDN URL to use instead of the relative path below. -->`
- [ ] No `TODO(verify)` markers and no mention of "the draft" or "draft notes" left in the text (search for both)
- [ ] DRAFT NOTES deleted, frontmatter filled in, `status` updated, the series plan row updated
