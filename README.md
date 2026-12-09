# The Personal Almanack

A book-inspired Jekyll site for tomduff.net. GitHub Pages builds it directly; no JavaScript or Node build is required.

## Local preview

With Ruby and Bundler installed:

    bundle install
    bundle exec jekyll serve

Open http://localhost:4000.

## Publishing

Review the content and merge to the configured Pages publishing branch (currently the repository default is master; verify Settings → Pages). Keep CNAME unchanged.

Add articles under _posts/YYYY-MM-DD-title.md with front matter containing layout: post and title. Chapter pages are Markdown. The shared stylesheet is assets/book.css. The network engraving is original SVG. EB Garamond loads from Google Fonts, with system serif fallbacks. No analytics.

The personal copy is a proposed draft; review before publishing.