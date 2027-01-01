# I Am Veralyn website setup

This repository contains the redesigned professional website for Veralyn Phelps. All seven pages and four photographs are included. The original repository README is preserved.

## Local development

- Run `python generate.py` from the repository root to regenerate the seven HTML pages in `dist/` after editing their content.
- Edit `dist/assets/styles.css` for design changes and `dist/assets/site.js` for interactions.
- Serve the static files with `python -m http.server 8000 --directory dist` and open http://localhost:8000.
- Commit both the generator and regenerated HTML when changing page content.

## Cloudflare Pages (Git-connected)

- Production branch: main
- Framework preset: None
- Build command: leave blank (the generated HTML is committed)
- Build output directory: dist
- Root directory: repository root

Connect the repository to Cloudflare Pages and first test the default pages.dev preview. Use a separate branch and pull request for future changes; review the preview before merging to main.

## Before migrating the domain

The contact button and some portfolio references still point to the current Squarespace site. Replace or migrate those destinations before cancelling Squarespace. Test all pages and external links, set up the final contact method, and confirm any email-related DNS records are preserved. Do not change the existing domain or subscription until approved.
