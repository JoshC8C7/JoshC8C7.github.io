# Josh’s blog

Personal Jekyll blog using [Contrast](https://github.com/niklasbuschmann/contrast).

## Pages

- `index.html`: title-only post archive at `/`.
- `about.md`: About page.
- `cv.md`: CV page. Replace the placeholder with your CV, and optionally link a PDF in `assets/`.
- `_config.yml`: site name, URL, navigation, and theme settings.

## Write a post

Create `_posts/YYYY-MM-DD-post-title.md`:

```markdown
---
layout: post
title: "Your post title"
---

Write your post in Markdown here.
```

Commit and push to `main`. GitHub Actions builds the site and publishes it to GitHub Pages.

## Run locally

Use Ruby 3.3 with Bundler:

```sh
bundle install
bundle exec jekyll serve
```

## Custom domain

Once the Pages site is live, set the domain in GitHub Settings → Pages and configure its DNS records. Update `url` in `_config.yml` to match the custom domain.

## Theme

Based on Contrast by Niklas Buschmann, released into the public domain. Theme licensing is in `UNLICENSE.txt` and bundled asset licenses are kept alongside those assets.
