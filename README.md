# Jekyll Resume

A responsive, print-friendly resume website built with Jekyll and deployed to GitHub Pages via GitHub Actions.

## Structure

```
_config.yml              site title, tagline, contact links, baseurl
index.md                 resume content (Markdown)
_layouts/                default.html (page shell), resume.html
assets/css/style.css     styling (light/dark mode + print styles)
.github/workflows/       GitHub Pages deploy workflow
```

## 1. Personalize

- `_config.yml`: set `author.email` and `author.linkedin` (blank values are hidden), and confirm `url` / `baseurl`.
- `index.md`: fill in employment dates, education and certifications.

## 2. Preview locally

```bash
bundle install
bundle exec jekyll serve --livereload
```

Open http://127.0.0.1:4000/my-profile/ (the `baseurl` is included). Commit the generated `Gemfile.lock`.

## 3. Publish

1. Push to the `main` branch.
2. In GitHub: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
3. The workflow builds and deploys on every push.

Site URL: `https://JyyB93.github.io/my-profile/`
For a user site (`https://JyyB93.github.io/`), name the repo `JyyB93.github.io` and set `baseurl: ""`.

## Print / PDF

Use your browser's Print → Save as PDF; the stylesheet has print styles.
