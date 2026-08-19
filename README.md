# Copilot Studio Blog — Jekyll Starter

A minimal Jekyll blog, ready to deploy on GitHub Pages, for writing about
Copilot Studio / Power Platform (or anything else).

## 1. Create the repo

- Go to GitHub → **New repository**
- Name it exactly: `yourusername.github.io` (replace `yourusername` with your
  actual GitHub username — this exact name is what makes GitHub Pages serve it
  at the root domain)
- Make it **Public**
- Don't initialize with a README (you already have one here)

## 2. Push these files

```bash
cd copilot-studio-blog
git init
git add .
git commit -m "Initial blog setup"
git branch -M main
git remote add origin https://github.com/yourusername/yourusername.github.io.git
git push -u origin main
```

## 3. Enable GitHub Pages

- In your repo: **Settings → Pages**
- Source: **Deploy from a branch**
- Branch: `main`, folder: `/ (root)`
- Save — your site will be live at `https://yourusername.github.io` within a
  couple of minutes

## 4. Personalize it

Edit these before your first real post:

- `_config.yml` — set `title`, `description`, `author`, `email`, `url`, and
  your `github_username` / `linkedin_username` / `twitter_username`
- `about.md` — update the bio and links
- Delete or rewrite `_posts/2026-08-19-welcome-and-first-notes.md`

## 5. Write a new post

Add a file to `_posts/` named `YYYY-MM-DD-title-slug.md`:

```markdown
---
title: "Your Post Title"
date: 2026-08-20
tags: [copilot-studio, governance]
---

Your content here, in Markdown.
```

Commit and push — GitHub Pages rebuilds automatically (usually live within
1–2 minutes).

## 6. Preview locally (optional but recommended)

Requires Ruby installed:

```bash
bundle install
bundle exec jekyll serve
```

Then open `http://localhost:4000`.

## Notes for your MVP contribution log

- Every published post has a permanent URL you can link in your contribution
  log (e.g. `https://yourusername.github.io/2026/08/19/welcome-and-first-notes/`)
- Add `jekyll-feed` (already included) so people can subscribe via RSS —
  useful for showing reach/subscribers over time
- Consider adding [Google Analytics](https://analytics.google.com) or
  [Plausible](https://plausible.io) later to track page views for your
  impact metrics
