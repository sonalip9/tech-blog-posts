# AGENTS.md

Markdown source and backups for the posts on **Build, Measure, Learn: Tech & Data** (Hashnode). See `README.md` for the layout and commit rules.

## Rules

- **No `mermaid` code blocks in posts.** Hashnode does not render them: readers see raw text. Draw the diagram as a hand-written SVG in the post's `assets/` folder and render it to PNG with `node scripts/render-images.mjs posts/<post folder> [image name]` (headless Chrome, Node 22 or newer). Commit both files.
- Embed the PNG, not the SVG, with alt text that states what the diagram shows. Put this comment on the line above it:
  `<!-- Hashnode: upload assets/<name>.png in the editor; it gives you a CDN URL to use instead of the relative path below. -->`
- Use the brand colors and fonts from `posts/01-monorepo-foundation/assets/*.svg` (cream `#FBF7F0`, blue `#2E5AA7`, ink `#1B2B66`, yellow `#FBEFC9`). Give the SVG `width` and `height` attributes: the script reads the size from them (2x for diagrams, 1x for covers 1200px wide or more).
- **Every post has a "What you will have at the end" section** in this order: one paragraph on the finished state (no commands), the `git clone --branch <tag>` commands to get it, the checks that prove it works, then the diagram or table. Account and CLI setup belongs in the steps. Post 1 is the model; `templates/post.md` has the skeleton.
- Keep this repo and Hashnode in sync: after a post changes on Hashnode, update `index.md` here, and the reverse.
- Commits: Conventional Commits, one module per commit, scope = the post or area (`post-02`, `series`, `readme`). See `README.md`.
