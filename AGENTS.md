# AGENTS.md

## Cursor Cloud specific instructions

### Repository overview

This is a **GitHub profile README repository** (`<username>/<username>`). It contains only a single `README.md` file — a decorative GitHub profile page with skill badges, GitHub stats widgets, and a blog post placeholder. There is no source code, no build system, no dependencies, and no services.

### Development workflow

- **No lint, test, or build commands exist.** The only "artifact" is the rendered Markdown on GitHub.
- To preview the README locally with GitHub-style rendering, use `grip` (Python package):
  ```
  pip install grip
  grip README.md 0.0.0.0:6419
  ```
  Then open `http://localhost:6419/` in a browser.
- Edits to `README.md` are picked up automatically by `grip` on page refresh — no restart needed.

### Key notes

- Since the repo has no code, there are no services to start, no databases, and no external dependencies.
- The `grip` tool uses the GitHub Markdown API by default; it may hit rate limits for unauthenticated requests. Pass a `--user` and `--pass` (GitHub token) flag if needed.
