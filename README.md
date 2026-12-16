# Senior project website

Static site for our Calvin University computer science senior project (darknet vs. greynet network telescopes). Plain HTML and CSS: no build step and no dependencies, so it will keep working without maintenance.

The analysis code lives in a separate repository: https://github.com/will-elsen/telescope-analysis

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole site (one page) |
| `css/style.css` | Styles |
| `assets/docs/` | Report, slides and papers (PDFs) |
| `assets/img/team/` | Team photos |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Publish on GitHub Pages

1. Create a repository on GitHub and push this folder to the `main` branch.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, and save.
4. After a minute the site is live at `https://<username>.github.io/<repository>/`.

All links in the site are relative, so it works at that address without changes.

## Update the content

- **Team bios**: replace the "Bio coming soon" text in the Team section. To add a photo, follow the comment at the top of that section.
- **Report, slides, papers**: put the file in `assets/docs/`, then follow the "HOW TO POST A DOCUMENT" comment above the Report section.
- **Project title**: it appears in the `<title>`, the `og:title` tag, the header, the hero heading and the footer.

## Preview locally

Open `index.html` in a browser. Nothing else is needed.
