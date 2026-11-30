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

## Building locally

```bash
bundle install
bundle exec jekyll serve
```

The site is built with Jekyll 4 and the gems listed in `Gemfile`. Pushes to `master` trigger the deployment workflow, which builds the site and publishes it to the `gh-pages` branch.
