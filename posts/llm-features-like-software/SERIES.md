# Series plan: Shipping LLM Features Like Software

Hashnode series: **Shipping LLM Features Like Software** (publication: Build, Measure, Learn).
Series description (for Hashnode): *Evals, ports and measured results for LLM features, built on free-tier and local models.*

Code repo: `ticket-triage-ai` (new, public, started from scratch: not from the fullstack template, and no post about setting it up).
Folder and `series:` value: `llm-features-like-software`.

## What this series is

A methods-and-results series, not a replication guide. Each post explains one engineering decision, how it was measured, and what the numbers were. Readers can open the repo at that post's tag to see the code, but no post asks them to rebuild it step by step.

The argument all five posts make: an LLM feature gets the same discipline as any other code. It sits behind a port the app owns, it has tests (evals) that gate CI, and every claim about it comes from a run.

What it shows a reader: TDD and port/adapter design applied to a non-deterministic component, honest measurement, cost awareness, and the judgement to say what was not measured.

## The running example

A support-ticket triage service: a ticket goes in, a category, a priority and a draft reply come out. Data is synthetic, generated and then hand-checked, so nothing private is involved.

## The pattern every post follows

1. **The problem**: the decision or risk this post is about.
2. **The method**: what was done and why, with the alternatives considered.
3. **Results**: a table. Every number comes from a run in the repo, with the run date, the commit and the pinned model IDs.
4. **What it cost**: tokens, latency, failure and rate-limit behaviour. Spend is mostly zero on free tiers, so also give a computed cost at paid list prices, labelled as computed, with the date the prices were read.
5. **What I would do differently**: including what was not measured.
6. **Reference code**: links to files at the post's tag. Code appears in the post only where it explains a decision (the port, a scorer, a CI gate).

## Posts

| # | Post | Method | Number it reports | Repo tag | Status |
|---|---|---|---|---|---|
| 01 | Evals before features | Write the spec and a hand-labelled eval set first. Put the model behind a `Triage` port with a fake adapter. Score with pytest: schema validity, category accuracy, priority accuracy. CI fails when the score drops below a threshold. | Baseline score on the eval set | `post-01` | planned |
| 02 | Same port, different models | Run the same eval set on local Ollama, Groq-hosted open models and Gemini's free tier. Handle structured output, timeouts, retries and rate limits in the adapters. | Accuracy, latency and failure rate per model; computed cost at paid list prices | `post-02` | planned |
| 03 | Observability on a budget | Log each call (model, tokens, latency, score) to Neon and chart it in a Dash app. Add a spend cap and a quality-drift alert. | One week of latency and quality drift | `post-03` | planned |
| 04 | Drafting replies with RAG | Retrieve help-doc passages and similar past tickets from Neon pgvector. Judge retrieval and the reply separately, and check any LLM judge against hand labels. | Retrieval recall and reply faithfulness, before and after tuning | `post-04` | planned |
| 05 | An MCP server for the triage service | Expose search and triage as MCP tools over the same ports, using the official Python SDK. Test with MCP Inspector, then check whether a model picks the right tool. | Tool-selection accuracy | `post-05` | planned |

Status values are defined in the [root `SERIES.md`](../../SERIES.md#status-values).

Dropped (Sonali, 2026-12-09): a sixth post on agent-assisted development. Skipping a repo-setup post is also deliberate.

Changed (Sonali, 2026-12-12): the repo is Python (uv, ruff, mypy, pytest, pydantic) instead of TypeScript, so one stack covers every post, including the Dash app. The repo's `docs/plan.md` records the decision.

Each post has a folder with an `index.md` at `planned` (outline only, frontmatter filled from this plan). Posts move to `draft-ready` when the repo tag exists and the outline matches it.

Next up: decide the eval set size and the repo tag names, then create the repo and write post 01.

## How we measure

These rules exist so every published number can be traced and none is invented.

- **Pinned models.** Record the exact model ID or Ollama model tag and version for each run. Say when a hosted model could change underneath the run.
- **Eval set.** Synthetic tickets, hand-labelled, kept in the repo. State the size, how it was generated, how it was checked, and that the same set is used in every comparison. Keep a held-out part that is never used while tuning prompts.
- **Free-tier limits shape the method.** Daily request and token limits cap the eval set size and how often a suite can run on a hosted model. Say so in post 02 rather than hide it.
- **CI default.** CI runs the eval suite against recorded responses, so a pull request never costs money or fails on a rate limit. A manual job runs it against a live model.
- **Run records.** Each reported run is a file in the repo (date, commit, model IDs, scores) that the post links to.
- **Computed costs.** Take paid list prices from the vendor page, link it, and give the date read. Never present a computed figure as money spent.
- **Not measured.** Each post lists what it did not measure.

## Options to cover per layer

Defaults are what the repo uses. Check current limits, prices and docs when writing each post.

| Layer | Default | Alternatives to list |
|---|---|---|
| Local model runtime | Ollama | llama.cpp, LM Studio |
| Hosted models (free tier) | Groq and Gemini | Other providers with a free tier, or a gateway such as OpenRouter |
| Eval runner | pytest with project-owned scorers | A dedicated eval tool such as promptfoo |
| Structured output | The provider's own JSON-schema support, validated with pydantic | Prompt-only JSON with a repair step |
| Vector store | pgvector on Neon | A dedicated vector database |
| Observability app | Dash on Neon, in the same uv project | A hosted LLM tracing tool; Grafana on the same data |
| MCP server | Official Python SDK | Other language SDKs |

## Facts read so far

Read on 2026-12-09 from stored copies of the vendor pages. Re-check each before it goes in a post.

- Ollama accepts a JSON schema in the `format` field, and the JS library supports it ([docs](https://docs.ollama.com/capabilities/structured-outputs), copy dated 2026-10-27).
- Groq's [rate-limit page](https://console.groq.com/docs/rate-limits) (copy dated 2026-12-08) shows one table headed "Free Plan Limits / Developer Plan Limits" and does not say which limits apply to which plan. For `openai/gpt-oss-20b` it lists 30 requests per minute, 1K per day, and 200K tokens per day. The free-tier numbers must be checked in the account's limits page.
- Gemini's [rate-limit page](https://ai.google.dev/gemini-api/docs/rate-limits) (copy dated 2026-11-02) gives no free-tier numbers and points to AI Studio.

## Open decisions

| Decision | Recommendation |
|---|---|
| Repo tag names | `post-01` to `post-05`, one per post. Tags are Sonali's to create. |
| Eval set size | About 50 tickets for post 01, sized against the daily token limits. |
| Public ticket dataset instead of synthetic | Not looked at yet. Synthetic stays the default. |
| License of the repo | To decide when the repo is created. |

## After the series

Nothing planned. Decide once the five posts are published.
