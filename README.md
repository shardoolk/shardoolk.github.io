# shardoolk.github.io

Personal academic website of Shardool Kulkarni, built with the [al-folio](https://github.com/alshedivat/al-folio) Jekyll template and deployed to GitHub Pages by the `Deploy site` workflow in `.github/workflows/deploy.yml`.

## Where things live

| What | File |
| --- | --- |
| Name, site URL, blog title, global settings | `_config.yml` |
| Home page bio and sidebar | `_pages/about.md` |
| Photo | `assets/img/prof_pic.jpg` (then uncomment `image:` in `_pages/about.md`) |
| Publications | `_bibliography/papers.bib` (`selected = {true}` puts a paper on the home page) |
| "In preparation" list | bottom of `_pages/publications.md` |
| Project pages | `_projects/*.md` (`img:` in the front matter adds a card thumbnail) |
| CV page | `_data/cv.yml` |
| CV PDF | `assets/pdf/Shardool_Kulkarni_CV.pdf` |
| News items on the home page | `_news/*.md` |
| Social links | `_data/socials.yml` |
| Blog posts | `_posts/YYYY-MM-DD-title.md` (then set `nav: true` in `_pages/blog.md` and `latest_posts.enabled: true` in `_pages/about.md`) |

## Publishing a change

Edit, commit, push to `main`. The workflow rebuilds the site in a few minutes; build errors appear under the repository's **Actions** tab.

## Local preview (optional)

```bash
docker compose up        # then open http://localhost:8080
```
