# Deploying this static site to GitHub Pages

This repository contains a simple static site (index.html). Follow the steps below to publish it on GitHub Pages.

Quick commands (using GitHub CLI `gh`):

```bash
# initialize local repo (run if not already a git repo)
git init
git branch -M main
git add .
git commit -m "Initial commit"

# create a public repo on GitHub and push the current folder
gh repo create <repo-name> --public --source=. --remote=origin --push

# (The included GitHub Actions workflow will build and publish to GitHub Pages automatically.)
```

Manual remote setup (no `gh`):

```bash
git init
git branch -M main
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

After pushing, open the repository Settings → Pages, or wait for the `pages` workflow to publish. Your site will be available at:

- For a repo named `<your-username>.github.io`: `https://<your-username>.github.io/`
- Otherwise: `https://<your-username>.github.io/<repo-name>/`

See `.github/workflows/pages.yml` for the workflow used to publish.
