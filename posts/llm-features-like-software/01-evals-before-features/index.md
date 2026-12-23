---
title: "Evals before features"
subtitle: ""
seoTitle: "" # at most 60 characters, so search results show it whole
slug: ""
series: "llm-features-like-software"
seriesPart: 1
repoTag: "post-01" # the tag in ticket-triage-ai that this post describes
tags: []
cover: "assets/cover.png" # 1200px wide or more, rendered from assets/cover.svg
status: planned # idea | planned | draft-ready | draft | review | ready | published | needs-sync (see the root SERIES.md)
hashnodeUrl: ""
publishedAt: ""
---

<!-- OUTLINE (from posts/llm-features-like-software/SERIES.md; replace with the post when writing starts)
- Problem: Why an LLM feature starts with a test set, not a prompt. Where it sits in the running example (support-ticket triage): the first post, so it introduces the example, the synthetic eval set and the port.
- Method: Write the spec and a hand-labelled eval set first. Put the model behind a `Triage` port with a fake adapter. Score with pytest: schema validity, category accuracy, priority accuracy. CI fails when the score drops below a threshold.
- Number it reports: Baseline score on the eval set
- Next: run the same eval set on several models (post 02).
-->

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
