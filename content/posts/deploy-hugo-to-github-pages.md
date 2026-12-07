---
title: "Deploying a Hugo Site to GitHub Pages"
date: 2026-11-30
draft: false
tags: ["hugo", "github-pages", "deploy"]
categories: ["Tutorial"]
author:
  name: "niumao"
  homepage: "https://github.com/niumao"
---

A full path from nothing to a live site at `https://<username>.github.io`.

## 1. Install Hugo

```bash
# Debian/Ubuntu/WSL
sudo apt install hugo

# macOS
brew install hugo

# Windows
choco install hugo-extended

Use the extended build if given the choice — many themes need it for SCSS. Verify with hugo version.

2. Create the site

The repo name determines the URL, so for https://<username>.github.io the repo must be named exactly that:

hugo new site <username>.github.io
cd <username>.github.io
git init

3. Add the theme

git submodule add https://github.com/joway/hugo-theme-yinyang.git themes/hugo-theme-yinyang

In hugo.toml:

baseURL = "https://<username>.github.io/"
theme = "hugo-theme-yinyang"

4. Preview locally

hugo server -D

5. Push to GitHub

Create a GitHub repo named exactly <username>.github.io, then:

git add .
git commit -m "init site"
git branch -M master
git remote add origin https://github.com/<username>/<username>.github.io.git
git push -u origin master

6. Deploy via GitHub Actions

Add .github/workflows/hugo.yml with a build-and-deploy workflow triggered on push to master, using actions/checkout (with submodules: recursive so the theme comes along),
peaceiris/actions-hugo, and actions/deploy-pages. Set Settings → Pages → Source to GitHub Actions.

Pushing changes to this file requires a Personal Access Token with the workflow scope — a token without it gets rejected specifically on pushes touching .github/workflows/.

**3. Build and check locally before pushing:**
```bash
hugo server -D
Open http://localhost:1313 and navigate to the post to confirm it renders.

4. Commit and push — this is just a normal content change, not a workflow-file change, so your existing token scope is fine for this one:
git add content/posts/deploy-hugo-to-github-pages.md
git commit -m "add deploy guide post"
git push origin master
