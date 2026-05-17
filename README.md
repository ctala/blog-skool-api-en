# blog-skool-api-en

Source repo for posts at [cristiantalasanchez.hashnode.dev](https://cristiantalasanchez.hashnode.dev/) — synced automatically via Hashnode's GitHub Sync feature.

## Posts

- `posts/complete-skool-api-guide-2026.md` — Pillar guide
- `posts/publish-podcast-episodes-skool-100-percent-automatic.md` — Case study 1
- `posts/upload-18-course-classroom-skool-one-script.md` — Case study 2

All three originally published at [dev.to/cristiantalasanchez](https://dev.to/cristiantalasanchez) — Hashnode versions are syndicated with `canonical_url` pointing to dev.to (no SEO duplication).

## How GitHub Sync works

1. Repo connected to Hashnode publication via Hashnode dashboard → Settings → GitHub
2. Push to `main` → Hashnode reads `posts/*.md` and publishes/updates corresponding posts
3. Edits in Hashnode UI sync back to the repo (bidirectional)

## Frontmatter

```yaml
title: "..."
slug: my-post-slug
subtitle: "..."
cover: https://...image-url.jpg
tags: tag1, tag2, tag3
published: true
hidden: false
canonical_url: https://original-source.com/post
```
