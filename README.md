# mathLab website

Design and templates of the [SISSA mathLab](https://mathlab.sissa.it) website: Additional CSS, block patterns and static HTML blocks.

The site runs on WordPress **without custom code**: no child theme, no custom plugins, no JavaScript of our own. It uses only:

| What | Where it lives in WordPress |
|---|---|
| [GeneratePress](https://wordpress.org/themes/generatepress/) (free theme) | Appearance › Themes |
| Additional CSS | Appearance › Customize › Additional CSS |
| Native blocks and patterns | Page and post editor |
| Static HTML blocks | Page editor, *Custom HTML* block |
| [TablePress](https://wordpress.org/plugins/tablepress/) (free plugin) | TablePress menu, publications only |

Built and tested with WordPress 7.2, GeneratePress 3.3.0 and TablePress 3.5.1.

> **No content here, only templates.** Pages, projects, news and publications live on the site. Nothing is synced automatically: after changing the CSS or a template on the site, update the matching file here.

## Contents

```
css/
  additional.css                    all the CSS of the site, in one file
patterns/
  software-page.html                page of a software
  software-card.html                card for the software list
  project-funded.html               post of a funded project
  project-industrial-collaboration.html
  project-network.html
  projects-list.html                automatic list of projects (one per category)
  book-card.html                    card for the books list
  news-card.html                    card for the news list
  latest-news-home.synced.html      latest news, home page (synced pattern)
  latest-news-sidebar.html          latest news, sidebar widget
  publications-page.html            filters and table of the Publications page
  latest-publications-home.html     latest publications, home page
  latest-publications-sidebar.html  latest publications, sidebar widget
  show-more.html                    collapsible second part of a list
html/
  line-chart.html                   static chart
  segmented-bar.html                static chart
tablepress/
  publications-template.csv         columns of the table, one sample row per type
```

## How to use the files

**CSS.** Paste the whole file into *Additional CSS*, replacing what is there. Colors, sizes and spacing are in section 02. Keep lines within 31 characters, the width of the WordPress panel.

**Blocks.** Open the page, then ⋮ › *Code editor*, and paste the content of the file. Back in the visual editor it becomes normal blocks.

**Widgets.** In *Appearance › Widgets* add an empty Paragraph and paste the code into it. Synced patterns are not accepted there.

**HTML.** Paste the files in `html/` into a *Custom HTML* block.

On GitHub, use the *Copy raw file* button to copy a file.

## Everyday updates

| Section | How it works | To add an item |
|---|---|---|
| Software | One page per software (parent: *Software*) and a list of cards | New page from `software-page`, then a `software-card` in the list |
| Projects | WordPress posts, one category per project type; the lists update by themselves | New post from a `project-*` pattern, with its category, tags and date (the year is shown) |
| Books | Cards on one page | `book-card` in the list, then add the cover |
| News | Cards on one page, linking to sissa.it | `news-card` at the top of the list, then update the *Latest news* pattern (home) and the sidebar widget |
| Publications | TablePress table; home and sidebar update by themselves | See below |

### Add a publication

1. In TablePress open the publications table, right-click row 2 › *Duplicate … › Duplicate row*.
2. Edit row 2: change the texts only, not the code around them. The year appears **twice** in its cell: `<span class="y2026">2026</span>`.
3. Different type? Copy the *Type* cell from a row of that type, or from `publications-template.csv`.
4. *Save Changes*. Home and sidebar always show the first three publications.

### At the start of a new year

Add the year to the filters, in the HTML block of the Publications page:

```html
<label><input type="radio" name="y-pub" id="pub-y2027"> 2027</label>
```

The CSS already covers the years 2011–2035 (end of section 30).

## Rebuild the site from scratch

1. Install GeneratePress and TablePress.
2. Upload the Naiv font in *Appearance › Fonts*. It is not in this repository: check its license before adding it.
3. Paste `css/additional.css`.
4. *Settings › Permalinks*: custom structure `/%category%/%postname%/`.
5. Create the patterns from `patterns/` (not the two sidebar files, which go in the widgets). Only `latest-news-home.synced.html` is a **synced** pattern.
6. Create the *Software* page with its cards, and one child page per software. The *Read more* link of a card is relative: `slug/`.
7. Create a category and a page for each project type, with the same slug (e.g. `funded-projects`). Paste `projects-list.html` into each page and choose its category in the Query Loop filters.
8. Import the latest CSV export of the publications table into TablePress, or start from `publications-template.csv`. If its ID is not 1, change `id=1` in the three publications codes.
9. Create the Books and News pages, with the cards one after another inside a Group block, and the Publications page. Then add the home and sidebar blocks. Link the "All …" buttons to their pages.
10. Add the images from the Media Library backup: they are not in this repository.

## Backup

This repository is **not** a full backup: the content, images, menus and settings are only on the site. Export them with *Tools › Export*, *TablePress › Export* and the Media Library, and keep those files **out of this repository** (`backup/` is ignored by Git), because they can contain names, emails and drafts.
