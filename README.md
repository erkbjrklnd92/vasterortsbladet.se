# Västerortsbladet

A minimal, static blog built with plain HTML, CSS, and vanilla JavaScript—hosted on GitHub Pages with content managed through **Decap CMS**.

## Live Links

- **Site:** https://erkbjrklnd92.github.io/vasterortsbladet.se/
- **Archive:** https://erkbjrklnd92.github.io/vasterortsbladet.se/arkiv.html
- **About:** https://erkbjrklnd92.github.io/vasterortsbladet.se/om.html
- **Admin (Decap CMS):** https://erkbjrklnd92.github.io/vasterortsbladet.se/admin/

## Project Structure

```text
.
├── admin/          # Decap CMS config (config.yml) and entry point (index.html)
├── data/           # JSON content files (posts.json, about.json)
├── index.html      # Main feed, dynamically loads posts from data/posts.json
├── arkiv.html      # Chronological archive grouped by year with anchor links
├── om.html         # About page, dynamically loads from data/about.json
└── styles.css      # Monochrome editorial stylesheet
