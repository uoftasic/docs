# UofT ASIC Public Documentation

Public team-level documentation and handbook for the **University of Toronto ASIC Design Team**, built with [Quarto](https://quarto.org/).

> Looking for technical chip design courses, EDA tool setup, or the Docker workbench? Visit **[edu.uoftasic.com](https://edu.uoftasic.com)**.

## Local Development

### Prerequisites

- [Quarto CLI](https://quarto.org/docs/get-started/) (`quarto --version`)

### Preview Locally

Start a live-reloading local server:

```bash
quarto preview
```

### Build Static Site

Render the complete site into `_site/`:

```bash
quarto render
```

## Project Structure

```text
.
├── _quarto.yml                 # Site configuration, navigation, and themes
├── index.qmd                   # Overview and directory
├── organization/               # Team mission, milestones, structure, and governance
├── initiatives/                # Design Kompetition, IC Hackathon, CanMUX, education & FOSSi
├── membership/                 # Joining, directorships, and community standards
├── partnerships/               # Sponsorship pathways and 2026-2027 tiers
├── operations/                 # Brand assets, channels, infrastructure, and doc maintenance
├── styles/                     # Light/dark SCSS themes (IBM Plex + official UofT ASIC palette)
├── assets/brand/               # Official UofT ASIC brand SVGs (from uoftasic.github.io)
└── .github/workflows/          # GitHub Actions build & GitHub Pages deployment
```

## Deployment (GitHub Pages)

The workflow in [`.github/workflows/publish.yml`](.github/workflows/publish.yml) validates `quarto render` on pull requests and deploys `_site/` to GitHub Pages on every push to `main`.

To enable deployment on GitHub:

1. Open **Settings -> Pages** in the repository.
2. Under **Build and deployment -> Source**, select **GitHub Actions**.
3. If using a custom domain (for example, `docs.uoftasic.com`), configure it in **Settings -> Pages** and update `website.site-url` in `_quarto.yml`.
