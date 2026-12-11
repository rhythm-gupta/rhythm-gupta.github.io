# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Jekyll-based personal blog/portfolio website hosted on GitHub Pages. The site is built using the Jekyll Now theme, which provides a minimal, responsive blog template optimized for GitHub Pages deployment.

**Key Information:**
- **Owner:** Rhythm Gupta (Product Guy)
- **Theme:** Jekyll Now (fork-based theme)
- **Hosting:** GitHub Pages
- **Domain:** Custom domain configured via CNAME
- **Analytics:** Google Analytics (UA-85168588-1)

## Architecture & Structure

### Core Jekyll Structure
- `_config.yml`: Main Jekyll configuration with site metadata, social links, and build settings
- `_layouts/`: HTML templates for different page types
  - `default.html`: Base template with header navigation and the light/dark toggle
  - `page.html`: Template for static pages
  - `post.html`: Template for blog posts
- `_includes/`: Reusable HTML components (analytics, meta tags, social icons, etc.)
- `_posts/`: Blog posts in Markdown format with YYYY-MM-DD-title.md naming convention
- `_sass/`: SCSS partials for styling
  - `_variables.scss`: Color scheme, fonts, and responsive breakpoints
  - `_highlights.scss`: Syntax highlighting styles
  - `_svg-icons.scss`: Social media icon styles
- `_site/`: Generated static site (excluded from version control)

### Content Structure
- **Main Pages:** Blog, Work, Sidequests, Book notes, Bucket List, Quotes (defined in navigation)
- **Blog Posts:** Personal reflections, product management insights, book reviews
- **Book Notes:** Separate collection under `booknotes/` directory
- **Styling:** Notebook design, see Theme Customization

### Development Workflow
The site uses Jekyll Now's "fork-first" workflow designed for GitHub.com editing, but local development is supported.

## Common Development Commands

### Local Development Setup
```bash
# Install Jekyll and GitHub Pages dependencies
gem install github-pages

# Serve the site locally with auto-reload
jekyll serve

# View at http://127.0.0.1:4000/
```

### Content Creation
```bash
# Create new blog post (follow naming convention)
# File: _posts/YYYY-MM-DD-title.md
# Include YAML front matter:
# ---
# layout: post
# title: "Post Title"
# ---
```

### Deployment
- **Automatic:** Push to master branch triggers GitHub Pages rebuild
- **Manual:** Any change to `_config.yml` forces rebuild
- **Verification:** Changes appear at the live site within minutes

## Theme Customization

The site uses a custom "lab notebook" design (Dec 2026): serif text in a narrow main column with monospace margin notes. All styling lives in `style.scss`; `_sass/_variables.scss`, `_highlights.scss` and `_svg-icons.scss` are no longer imported.

### Color Scheme
"Field notes" palette, defined as CSS custom properties (`--paper`, `--ink`, `--soft`, `--rule`, `--accent`) at the top of `style.scss`:
- Dark: paper `#131812`, ink `#dfe6d2`, accent `#8fd08a`
- Light: paper `#f2f1e3`, ink `#232c1e`, accent `#2c6a3a`
- Light is the default for everyone, regardless of system setting. The header button switches to dark (`html[data-mode]`, stored in `localStorage`).
- Never hard-code colours or inline styles in pages; use the variables so both modes work.

### Navigation
Hardcoded in `_layouts/default.html`: Writing (`/blog`), Work, Sidequests, Book notes (`/book-notes`), Bucket list, Quotes.

### Layout building blocks
- `.row` = main column (`.main`) + margin notes (`<aside class="side">`); stacks below 820px.
- `.entry` post rows, `.quest` sidequest rows, `.board` bucket list tiles, `.shelf` / `.spine` book shelves and spines, `.prose` for Markdown content.

### Data-driven sections
- Sidequests are currently HIDDEN. To show them, set `show_sidequests: true` in `_config.yml` and remove `published: false` from `sidequests.md`.
- `_data/sidequests.yml`: the Sidequests log. Append new quests at the bottom; numbering and tallies are automatic (`_includes/quests.html`).
- `_data/bucket_list.yml`: bucket list items; set `done: true` (and optional `url:`) to tick one off. Counts on the home page and `/bucket-list/` are computed.
- `_data/bookshelf.yml`: the bookshelf on `/book-notes/` and the home page. Every book read, grouped into shelves, with its cover colours (`bg`, `ink`) and a `font` style (`serif | sans | heavy | hand | mono`). Add `notes: <post url>` to link a spine to its notes page (it then gets a ribbon); books without `notes` show as plain spines. Rendered by `_includes/shelf.html` and `_includes/spine.html`. Spine colours are the one allowed exception to the no-hard-coded-colours rule.
- Book notes live in `booknotes/_posts/`; `book_author:` in the front matter shows under the title on `/book-notes/`.
- Post front matter `blurb:` is the one-line excerpt shown on the home page and `/blog/`.

## Content Guidelines

### Blog Posts
- Use descriptive filenames following YYYY-MM-DD-title.md format
- Include proper YAML front matter with layout and title
- Topics focus on: product management, entrepreneurship, personal development, book reviews

### Markdown Support
- GitHub Flavored Markdown (GFM) enabled
- Syntax highlighting via Rouge
- Kramdown processor for enhanced Markdown features

## Configuration Notes

### Jekyll Settings
- Permalink structure: `/:categories/:year/:month/:day/:title:output_ext`
- Theme: Minima with Jekyll Now customizations
- Plugins: jekyll-sitemap, jekyll-feed, jekyll-seo-tag
- Sass compilation: expanded style (not minified)

### Analytics & SEO
- Google Analytics tracking enabled for production environment
- Jekyll SEO Tag plugin for meta tags and structured data
- RSS feed automatically generated
- Sitemap.xml automatically generated

## File Exclusions
The following files are excluded from the generated site:
- Gemfile, Gemfile.lock
- LICENSE, README.md, CLAUDE.md
- CNAME (used for GitHub Pages domain configuration)