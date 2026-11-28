# shardoolk.github.io

My personal website, live at **https://shardoolk.github.io**.
It is built with the [al-folio](https://github.com/alshedivat/al-folio) template.

## How publishing works

1. Edit a file in this folder (any text editor works, e.g. VS Code or Notepad).
2. Save it, then in a terminal opened in this folder run:

   ```
   git add -A
   git commit -m "Short note on what I changed"
   git push
   ```

3. Wait 3–8 minutes. GitHub rebuilds the site automatically.
   - Progress: https://github.com/shardoolk/shardoolk.github.io/actions
   - Green tick = live. Red cross = something broke; click it to see the error.
4. Open the site and press **Ctrl+F5** to skip the browser's old copy.

> Text files here are picky about indentation and quotes. If a build fails right after an edit,
> the mistake is almost always in the file you just changed.

---

## Common changes

### Change my picture
1. Put the new photo at `assets/img/prof_pic.jpg` (same name, replacing the old one).
   A roughly 3:4 portrait crop under ~1 MB works best.
2. Publish.

### Edit the home page text
Open `_pages/about.md`. Everything below the second `---` line is the bio.
The lines under `more_info:` are the small text under the photo (group, city).
`**word**` makes text **bold**, `[text](https://link)` makes a link.

### Add a paper
1. Open `_bibliography/papers.bib` and paste a new entry at the top
   (newest first). Copy an existing entry and change the fields:

   ```bibtex
   @article{kulkarni2027example,
     abbr        = {iScience},
     bibtex_show = {true},
     selected    = {true},
     title       = {Title of the paper},
     author      = {Kulkarni, S. and S{\'a}ez, P.},
     journal     = {Journal name},
     volume      = {1},
     pages       = {123},
     year        = {2027},
     doi         = {10.xxxx/xxxxx},
     html        = {https://doi.org/10.xxxx/xxxxx},
     code        = {https://link-to-code},
     dimensions  = {true}
   }
   ```

   - The first line (`kulkarni2027example`) must be unique.
   - `selected = {true}` also shows it on the home page. Remove that line to show it only on the Publications page.
   - `code`, `volume`, `pages` are optional; delete lines you don't need.
   - To attach a PDF: put the file in `assets/pdf/` and add `pdf = {filename.pdf},`.
   - Accents use LaTeX: `S{\'a}ez` → Sáez.
2. **New journal?** The coloured badge on the left comes from `abbr`. Add the journal to
   `_data/venues.yml` to give it a link and colour:

   ```yaml
   "Nature Comms":
     url: https://www.nature.com/ncomms/
     color: "#2a6f97"
   ```

3. Remove the paper from the **In preparation** list at the bottom of `_pages/publications.md` if it was there.
4. Publish.

### Add a news item
Create a new file in `_news/`, named like `2027-03-talk.md`:

```markdown
---
layout: post
date: 2027-03-01
inline: true
related_posts: false
---

Gave a talk at *Conference Name* in City. [Slides](https://link)
```

Only the month and year are shown, so the day can stay `01`. The home page shows the 5 most recent.

### Update the CV
- **CV page** (the web version): edit `_data/cv.yml`. Copy an existing entry in the same section and change it; keep the indentation exactly the same.
- **Downloadable PDF**: replace `assets/pdf/Shardool_Kulkarni_CV.pdf` with the new file (same name).

### Add or edit a project
Project pages live in `_projects/`. Copy one (e.g. `5_hpc-solvers.md`) to a new name and edit it.
- `title` / `description`: shown on the project card.
- `category`: groups projects on the Projects page.
- `importance`: lower numbers appear first.
- Optional thumbnail: put an image in `assets/img/` and add `img: assets/img/yourimage.jpg` to the top section.

### Change social links (email, Scholar, LinkedIn, …)
Edit `_data/socials.yml`. Put `#` in front of a line to hide that icon.

### Start a blog
1. Add posts as `_posts/2027-01-15-my-title.md` (copy the top section of a news item, add `title: My title`).
2. In `_pages/blog.md` set `nav: true`.
3. In `_pages/about.md` set `latest_posts: enabled: true`.

---

## Where things live

| What | File |
| --- | --- |
| Site name, address, global settings | `_config.yml` |
| Home page bio | `_pages/about.md` |
| Photo | `assets/img/prof_pic.jpg` |
| Publications | `_bibliography/papers.bib` |
| Journal badge colours | `_data/venues.yml` |
| "In preparation" list | bottom of `_pages/publications.md` |
| News | `_news/` |
| Projects | `_projects/` |
| CV page / CV PDF | `_data/cv.yml` / `assets/pdf/Shardool_Kulkarni_CV.pdf` |
| Social icons | `_data/socials.yml` |
| News date format (month + year) | `_includes/news.liquid` (my override of the theme's file) |

The `docs/` folder has the template's full documentation if you need something not covered here
(start with `docs/CUSTOMIZE.md` and `docs/FAQ.md`).
