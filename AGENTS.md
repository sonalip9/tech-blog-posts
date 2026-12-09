# AGENTS.md

Markdown source and backups for the posts on Sonali's Hashnode blog. Posts live in `posts/<series>/` (or `posts/standalone/`). See `README.md` for the layout and commit rules, and `SERIES.md` for the series index and status values.

## Rules

- **No `mermaid` code blocks in posts.** Hashnode does not render them: readers see raw text. Draw the diagram as a hand-written SVG in the post's `assets/` folder and render it to PNG with `node scripts/render-images.mjs posts/<series>/<post folder> [image name]` (headless Chrome, Node 22 or newer). Commit both files.
- Embed the PNG, not the SVG, with alt text that states what the diagram shows. Put this comment on the line above it:
  `<!-- Hashnode: upload assets/<name>.png in the editor; it gives you a CDN URL to use instead of the relative path below. -->`
- Use the brand colors and fonts from `posts/fullstack-monorepo/01-monorepo-foundation/assets/*.svg` (cream `#FBF7F0`, blue `#2E5AA7`, ink `#1B2B66`, yellow `#FBEFC9`). Give the SVG `width` and `height` attributes: the script reads the size from them (2x for diagrams, 1x for covers 1200px wide or more).
- **Every post in the fullstack series has a "What you will have at the end" section** (the AI series is methods and results, so its template has "Results" and "Reference code" sections instead) in this order: one paragraph on the finished state (no commands), the `git clone --branch <tag>` commands to get it, the checks that prove it works, then the diagram or table. Account and CLI setup belongs in the steps. Post 1 of the fullstack series is the model; the series template (`templates/<series>.md`) has the skeleton.

## Writing and checking a post

These come from the review of posts 3 to 7. The series template (`templates/<series>.md`) has the skeleton and the checklist.

- **Run it, then write it.** Run every command against the post's template tag, and against real (free) accounts where the post needs them. Paste real output, with secrets and resource IDs replaced by placeholders. Record what was run, with the date, and what was not, in the `DRAFT NOTES` comment at the top, and mark each step not run with an inline `TODO(verify)`. Before publishing, delete the notes and turn every `TODO(verify)` into a plain sentence that says what was not checked ("I have not run this against a real repository"). Readers must never see `TODO` markers or references to "the draft" or "the draft notes"; posts 4 to 7 went live with them and had to be edited on Hashnode.
- **CLI over dashboard.** Use a CLI command or an API call wherever one exists. Mark each unavoidable click as `**Dashboard step:**` with the menu path as it appears on screen, and list them all under "The steps that need a dashboard" in "What you need".
- **Use the tool's own features, not hand-written code.** If a framework or vendor ships it (Nest's `ConfigModule` and `class-validator`, Render's `checksPass` trigger and CLI), use that instead of a custom client or validator.
- **No workarounds.** If a tool is broken for our case (for example a Terraform provider that cannot update free services), change the approach, say why in the post, and record the plan change in `DRAFT NOTES` and the row in the series' `SERIES.md`.
- **Secrets stay out of shells and output.** Enter them at a prompt (`gh secret set`, `doppler secrets set`), and check connection details without printing a password.
- **Check facts with a date.** Prices, free-tier limits and versions come from the vendor's page, linked, with the date read in `DRAFT NOTES`. Open every link before publishing; template links point at the post's tag.
- **Keep cross-references true.** When a part changes its plan, update what earlier and later posts say about it ("Part 6 creates...", "In part 7 we add...").
- **SEO title: 60 characters at most.** Count the `seoTitle` frontmatter value (`echo -n "<title>" | wc -m`). If Hashnode changes it on publish, copy the live value back and keep it within 60.
- **Template tags.** `templateTag`, the "In short" link, the clone commands and `git diff <previous tag> <tag>` all name the same tag. If the template is fixed after a tag, the post points at the patch tag (`v0.5.1`). Tags are created by Sonali only.
- **Status.** Use the values defined in the root `SERIES.md` and keep the frontmatter and the series plan's row the same. Only a post that passes the checklist is `ready`; set `needs-sync` whenever a backup fix still has to be made on Hashnode, or the reverse.
- **Backups merge last.** A post's backup PR merges after its template PR is merged and tagged.

## Sync and commits

- Keep this repo and Hashnode in sync: after a post changes on Hashnode, update `index.md` here, and the reverse.
- Commits: Conventional Commits, one module per commit, scope = the post or area (`post-02`, `series`, `readme`). See `README.md`.
