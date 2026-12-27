# Västerortsbladet

A minimal, static blog built with plain HTML, CSS, and vanilla JavaScript—hosted on GitHub Pages with content managed through **Decap CMS**[span_1](start_span)[span_1](end_span).

## Live Links

- **Site:** https://erkbjrklnd92.github.io/vasterortsbladet.se/[span_2](start_span)[span_2](end_span)
- **Archive:** https://erkbjrklnd92.github.io/vasterortsbladet.se/arkiv.html[span_3](start_span)[span_3](end_span)
- **About:** https://erkbjrklnd92.github.io/vasterortsbladet.se/om.html[span_4](start_span)[span_4](end_span)
- **Admin (Decap CMS):** https://erkbjrklnd92.github.io/vasterortsbladet.se/admin/[span_5](start_span)[span_5](end_span)

## Features

- **Monochrome editorial design** with a circular site logo (`images/vblogo.png`) in the header and as the favicon across pages.
- **Rich text / Markdown support** in blog posts and the About page (bold, italic, inline code, links, blockquotes, and bulleted/numbered lists), rendered safely via a lightweight client-side Markdown parser (`renderMarkdown()`).
- **Decap CMS in Swedish (`locale: "sv"`)** with GitHub OAuth via a Cloudflare Worker, custom `logo_url`, `site_url`, and helpful field hints.
- **Separate posts & drafts workflow:** Folder-based post management (`data/posts/`) with `publish_mode: editorial_workflow` for drafts, review, and publishing *(if you've switched over from `data/posts.json`)*.

## Project Structure

```text
.
├── admin/       # Decap CMS config (config.yml) and entry point (index.html with favicon & preview CSS)[span_6](start_span)[span_6](end_span)
├── data/        # JSON content files (about.json and posts/ or posts.json)[span_7](start_span)[span_7](end_span)
├── images/      # Site logo/favicon (vblogo.png) and media uploads
├── index.html   # Main feed, dynamically loads posts and renders Markdown
├── arkiv.html   # Chronological archive grouped by year with anchor links[span_8](start_span)[span_8](end_span)
├── om.html      # About page, dynamically loads from data/about.json[span_9](start_span)[span_9](end_span)
└── styles.css   # Monochrome editorial stylesheet (includes logo, blockquote, list, and link styles)[span_10](start_span)[span_10](end_span)
