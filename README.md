# champaignengineering

Dev site for Champaign Engineering & Sales, LLC, built with the
[Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes) remote theme
(from `mmistakes/mm-github-pages-starter`).

Live dev URL: https://philiph966.github.io/

- Pages: `index.md` (Home, splash layout), `_pages/services.md`, `_pages/about.md`, `_pages/contact.md`
- Top nav: `_data/navigation.yml`
- `baseurl` is empty in `_config.yml`; use `relative_url` for internal links

## Production

Live at https://www.champaignengineering.com. Pushing to GitHub does not update the live site; run `deploy` to build and upload it (`deploy -n` for a dry run).
