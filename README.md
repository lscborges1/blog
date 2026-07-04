# lscborges1/blog

Engineering blog of Lucas Borges — software architecture, distributed systems, and AI workflows.

## Structure

```
docs/           # Markdown content
docs/posts/     # Blog posts (synced from Obsidian vault blog/published/)
mkdocs.yml      # Site config
.github/workflows/deploy.yml  # Auto-deploy to GitHub Pages on push to main
```

## How posts get published

1. Written in the Obsidian vault under `blog/published/`.
2. Synced here via `blog_publish.sh` (Hermes cron).
3. Pushed to `main` → GitHub Actions builds and deploys to GitHub Pages.

## Local preview

```bash
pip install "mkdocs-material[imaging]" mkdocs-rss-plugin
mkdocs serve
```

---

Built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/).
