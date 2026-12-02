# shwetaiisc.github.io

Personal academic website of Shweta Pandey, built with the [al-folio](https://github.com/alshedivat/al-folio) Jekyll theme.
Pushing to `main` runs `.github/workflows/deploy.yml`, which builds the site and publishes it to the `gh-pages` branch.

## Where to edit things

| What | File |
|---|---|
| Bio, subtitle, photo settings | `_pages/about.md` |
| Profile photo | `assets/img/prof_pic.jpg` |
| Published papers | `_bibliography/papers.bib` (paste BibTeX; add `selected = {true}` to show on the home page) |
| Papers in preparation | `_pages/publications.md` |
| News | `_news/` (one file per item, named `YYYY-MM-DD-short-name.md`) |
| Education, experience, awards, talks, projects, skills | `_data/cv.yml` |
| CV PDF | `assets/pdf/Shweta_CV_PhD.pdf` |
| Email, Scholar, GitHub, LinkedIn icons | `_data/socials.yml` |
| Venue badge colours (ATC, SIGMOD, ...) | `_data/venues.yml` |
| Blog posts | `_posts/` (one file per post, named `YYYY-MM-DD-title.md`; see `_drafts/example-post.md`) |
| Site-wide settings (name, description, SEO) | `_config.yml` |

All of these can be edited directly in the GitHub web editor.

## Local overrides

- `_includes/news.liquid` overrides the theme's news list to show dates as "Mon YYYY" instead of "Mon DD, YYYY".
- `_layouts/about.liquid` overrides the home page layout to capitalize the "News", "Latest Posts" and "Selected Publications" headings, and to hide "Latest Posts" until there is at least one post.

## Preview locally (optional)

```bash
docker run --rm -p 4000:4000 -v "$PWD":/srv/jekyll -w /srv/jekyll ruby:3.3 \
  bash -c "bundle install && bundle exec jekyll serve --host 0.0.0.0"
```

Then open http://localhost:4000.
