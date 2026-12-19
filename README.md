# MkDocs Resume

A responsive resume website built with MkDocs Material and deployed to GitHub Pages using GitHub Actions.

## 1. Personalize

Edit `docs/index.md` and replace:
- `YOUR_EMAIL`
- `YOUR_GITHUB_USERNAME`
- `YOUR_LINKEDIN_URL`
- Employment dates, education, certifications, and any project details you want to correct or expand

Edit `mkdocs.yml` and replace `YOUR_GITHUB_USERNAME` and `YOUR_REPOSITORY` in `site_url` and `repo_url`.

## 2. Preview locally

```bash
python -m venv .venv
# macOS / Linux
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1

pip install -r requirements.txt
mkdocs serve
```

Open the local URL printed by MkDocs (usually http://127.0.0.1:8000).

## 3. Publish to GitHub Pages

1. Create a GitHub repository, for example `my-resume`.
2. Push this project to the repository's `main` branch.
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **GitHub Actions**.
5. The workflow in `.github/workflows/deploy.yml` will build and deploy the site after each push to `main`.

Your site will be available at:

`https://YOUR_GITHUB_USERNAME.github.io/YOUR_REPOSITORY/`

For a user site URL (`https://YOUR_GITHUB_USERNAME.github.io/`), name the repository exactly `YOUR_GITHUB_USERNAME.github.io` and update `site_url` accordingly.
