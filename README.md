# LJT-Homepage

Personal academic homepage of **Junteng Liu**, built with the [Academic Pages](https://github.com/academicpages/academicpages.github.io) Jekyll template and hosted on GitHub Pages.

## Site pages

- **About** (`/`) — biography, research interests, academic background, research experience, skills, publications and contact information.
- **Publications** (`/publications/`) — the publication list.

## Where the content lives

| Path | Purpose |
| --- | --- |
| `_config.yml` | Site title, author profile, contact links and site URL |
| `_pages/about.md` | About page content, including the publication list |
| `_pages/publications.html` | Publications subpage |
| `_publications/` | Structured publication records |
| `_data/navigation.yml` | Header navigation |

## Building and publishing

```bash
bundle install
bundle exec jekyll serve
```

Pushes to `master` trigger the deployment workflow, which builds the site with Jekyll and publishes the generated site to the `gh-pages` branch.

GitHub Pages serves the site from **Settings → Pages → Deploy from a branch → `gh-pages` / root**, at
`https://spaldingpitzenur80634.github.io/LJT-Homepage/`. Enabling Pages for a repository is a one-time
repository-settings action; the workflow itself only builds and publishes the site files.
