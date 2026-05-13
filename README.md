# Gal Mendelson — GitHub Pages Website

This is a starter personal academic website built with **Quarto** and designed to be hosted on **GitHub Pages**.

## What is included

- `index.qmd` — homepage
- `research.qmd` — research agenda
- `publications.qmd` — publication list template
- `teaching.qmd` — teaching page
- `students.qmd` — student recruiting page
- `collaboration.qmd` — collaboration, speaking, and applied projects
- `contact.qmd` — contact page
- `styles.css` — custom styling
- `_quarto.yml` — Quarto website configuration

## How to preview locally

1. Install Quarto: https://quarto.org/docs/get-started/
2. Open this folder in VS Code or a terminal.
3. Run:

```bash
quarto preview
```

## How to render the site

Run:

```bash
quarto render
```

This creates a `docs/` folder. GitHub Pages can serve the website from that folder.

## How to publish on GitHub Pages

1. Create a GitHub repository, for example:

```text
galmendelson.github.io
```

2. Upload all these files to the repository.

3. Run locally:

```bash
quarto render
```

4. Commit and push the generated `docs/` folder.

5. In GitHub, go to:

```text
Settings → Pages
```

6. Under **Build and deployment**, choose:

```text
Deploy from a branch
```

7. Select:

```text
main branch / docs folder
```

8. Save.

Your website should appear at:

```text
https://galmendelson.github.io
```

## Custom domain

If you buy a domain, such as `galmendelson.com`, you can connect it from GitHub Pages settings. Add the domain in the GitHub Pages custom domain field, then configure DNS with your domain provider.

## Updating the site

Edit the `.qmd` files, then run:

```bash
quarto render
```

Commit and push the changes.

## Important edits to make

Before publishing, update:

- email address if needed;
- GitHub link;
- Google Scholar link;
- LinkedIn link;
- office location;
- real publications;
- CV file as `cv.pdf`;
- site URL in `_quarto.yml` if using a custom domain.
