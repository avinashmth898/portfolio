# Avinash Kumar's portfolio

Live site: **https://avinashmth898.github.io/portfolio/**

Java backend engineer (Spring Boot, microservices) building RAG search, multi-agent LLM pipelines and data platforms. The site has a home page and one case study per project:

| Page | What it covers |
|---|---|
| [`index.html`](index.html) | Summary, projects, approach, experience, skills, education, contact |
| [`work/legal-doc-finder.html`](work/legal-doc-finder.html) | On-premises hybrid RAG search for a law firm |
| [`work/aspirant-dna.html`](work/aspirant-dna.html) | Multi-agent LLM exam prep with OCR and answer evaluation |
| [`work/databroker.html`](work/databroker.html) | Spring Boot microservices: streaming ETL engine, connectors, usage billing |
| [`work/ednuvo.html`](work/ednuvo.html) | School management suite (Spring Boot + React) deployed for four schools |

## How it's built

Plain HTML, CSS and a little JavaScript, with no framework and no build step, so GitHub Pages serves the files as they are.

```
index.html               home page
work/*.html              case studies
assets/css/site.css      all styles; dark and light themes are CSS variables at the top
assets/js/site.js        theme toggle, mobile menu, lightbox, scroll reveal (the site works without it)
assets/img/              portrait, social preview image (og-image.png), project screenshots in work/
assets/Avinash_Kumar_Resume.pdf
favicon.svg
```

- **Themes:** follows the visitor's system setting; the toggle stores a choice in `localStorage`.
- **Diagrams** are HTML, not images, so they stay sharp, follow the theme and stack vertically on phones.
- **Screenshots** come from local demo instances with generated, fictional data.

## Preview locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Updating

- **Résumé:** replace `assets/Avinash_Kumar_Resume.pdf` (keep the file name, or update the links).
- **A project:** edit its card in `index.html` and its page in `work/`.
- **Screenshots:** add JPEGs around 1600 px wide to `assets/img/work/` and reference them with `width`/`height` set.
- **Social preview:** `assets/img/og-image.png` (1200 × 630).

Pushing to `main` publishes the site through GitHub Pages.
