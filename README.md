# mathLab website

Design and templates of the [SISSA mathLab](https://mathlab.sissa.it) website: Additional CSS, block patterns and static HTML blocks. Sister repository: [rozzagroup-website](https://github.com/lmingott-lgtm/rozzagroup-website).

The site runs on WordPress **without custom code**: no child theme, no custom plugins, no JavaScript of our own. It uses only:

| What | Where it lives in WordPress |
|---|---|
| [GeneratePress](https://wordpress.org/themes/generatepress/) (free theme) | *Appearance › Themes* |
| Additional CSS | *Appearance › Customize › Additional CSS* |
| Native blocks and patterns | Page and post editor |
| Static HTML blocks | Page editor, *Custom HTML* block |
| [TablePress](https://wordpress.org/plugins/tablepress/) (free plugin) | *TablePress* menu, publications only |
| [The SEO Framework](https://wordpress.org/plugins/autodescription/) (free plugin) | *SEO* box of every page and project: titles and descriptions for search engines |

Built and tested with WordPress 7.2, GeneratePress 3.3.0 and TablePress 3.5.1.

> **No content here, only templates.** Pages, projects, news and publications live on the site. The files here are the master copies: change them here first, then copy the result to the site. Nothing is synced automatically.

## Contents

```
css/
  additional.css                    all the CSS of the site, in one file
html/
  line-chart.html                   static chart
  segmented-bar.html                static chart
patterns/
  software-page.html                page of a software
  software-card.html                card for the software list
  project.html                      post of a project, for every category
  projects-list.html                automatic list of projects (one page per category)
  book-card.html                    card for the books list
  news-card.html                    card for the news list
  latest-news-home.html             latest news, home page (synced pattern)
  latest-news-sidebar.html          latest news, sidebar widget
  publications-page.html            filters, table and counter of the Publications page
  latest-publications-home.html     latest publications, home page
  latest-publications-sidebar.html  latest publications, sidebar widget
  show-more.html                    collapsible second part of a list
tablepress/
  publications-template.csv         columns of the table, one sample row per type
```

## How to use the files

**CSS.** Paste the whole file into *Additional CSS*, replacing what is there.

**Patterns.** Open the page, then *Options (⋮) › Code editor*, and paste the content of the file. Back in the visual editor it becomes normal blocks. Do not reformat these files or add comments to them: they are written exactly as WordPress saves the blocks.

**Widgets.** In *Appearance › Widgets* add an empty Paragraph and paste the code into it. Synced patterns are not accepted there.

**HTML.** Paste the files in `html/` into a *Custom HTML* block. The comment at the top of each file says which values to change.

On GitHub, use the *Copy raw file* button to copy a file.

## The Additional CSS

**Where it lives.** *Appearance › Customize › Additional CSS*, with GeneratePress active. WordPress stores it in the database, once per theme, and prints it after the GeneratePress styles, so it wins over the Customizer settings, mostly without `!important`. WordPress loads it in the block editor too.

**How to change it.**

1. Edit `css/additional.css`.
2. Raise `Version` in its header and add a line to the changelog below.
3. Select all in the Customizer box, paste the new file, *Publish*.
4. Commit.

Never fix things only in the Customizer box: the next paste would erase the fix.

**Format.** 2-space indent, one declaration per line, properties in alphabetical order with the local variables first. The Customizer box is only about 31 characters wide, so the copy on the site can be wrapped at that width to read it more easily: the rules are the same, and pasting this file as it is gives the same result. The icons are long `data:` URLs split with `\` at the end of the line: their continuation lines start at column 0 on purpose (any indent would end up inside the URL).

**Organization.** The index at the top of the file lists the 28 sections. Sections 01–18 are the same on both sister sites; the following ones are specific to this site. The ones to know:

| Section | What it holds |
|---|---|
| 02. Design tokens | every color, size, spacing, radius, shadow and duration, as `--*` variables. Change a value here and it changes everywhere |
| 03. Color schemes | the tokens components read (`--tx-*`, `--line*`, `--btn*`, `--focus`). Dark boxes only redefine them, so their content changes color by itself |
| 08. Layout engine | vertical rhythm: groups, columns and covers stack their children with `gap: var(--gap)`. A component changes its spacing by setting `--gap`, never with margins on single blocks |
| 19–27. Site-specific parts | features and stats, show more, charts, people and projects, news, publications, posts, search and archives |
| 28. Block editor | only what the editor needs to look like the site |

**Rules followed in the file.**

- Every class starts with `m-` and follows BEM: block `m-card`, element `m-people__name`, modifier `m-card--small` (always together with the base class).
- **Group inner container.** With a classic theme WordPress wraps the content of most Group blocks in a `<div>` whose class contains `inner-container`. The wrapper gets `display: contents`, and every rule about the direct children of a group is written for both cases, with and without `[class*="inner-container"]`. Keep this pattern in new rules.
- **Block editor.** In the editor `.is-root-container` takes the place of `.entry-content`: rules about the content box name both.
- Rules that adjust core blocks start with `body` to win without `!important`; each `!important` left has a comment saying why.
- Breakpoints: phone ≤ 640px, tablet 641–1024px, desktop ≥ 1025px; at 769px GeneratePress moves the sidebar under the content. Media queries sit next to the component they change.
- With the "reduce motion" system setting there are no animations. Nothing is ever hidden behind a hover.
- Text that only screen readers must hear is written in the CSS after a slash: `content: "↗" / " (opens in a new tab)"`.

**Colors.** Few colors, each with its job, so that the text always has enough contrast (at least 4.5:1; 3:1 for borders, icons and focus).

| Color | Used for | Not for |
|---|---|---|
| Blue `--c-blue` | headings, links, labels, borders of fields, keyboard focus | |
| Navy `--c-navy` | strong text, links on hover, text on orange | |
| Orange `--c-orange` | backgrounds, borders, dashes, dots; keyboard focus on dark backgrounds | text on light backgrounds |
| Dark orange `--c-orange-d` | text of the buttons | |
| Light `--c-light` | content background, text on dark backgrounds | |

**Buttons.** They read four tokens: `--btn-bg` (background), `--btn` (text), `--btn-fill` and `--btn-on` (background and text on hover). To change the buttons everywhere, change these tokens in section 03.

| Background | Button | On hover |
|---|---|---|
| Light | pale orange, dark orange text | orange, navy text |
| Dark | translucent white, light text | light, navy text |
| Pictures (`m-reveal`) | translucent navy, light text | light, navy text |

**Font.** The home page uses the Naiv font (`--font-naiv`, section 02). Upload the file in *Appearance › Fonts*: WordPress then loads it by itself, on the site and in the editor. The name shown there must be exactly `Naiv`. If it is missing, the titles fall back to Arial.

## Site-wide settings

| Where | Setting |
|---|---|
| *Settings › Permalinks* | Custom structure `/%category%/%postname%/` |
| *Appearance › Fonts* | Naiv, uploaded |
| *Appearance › Widgets* | Sidebar: search, *Latest news*, *Latest publications* |
| *SEO* | Titles end with *SISSA mathLab*, added by the plugin. No extensions |
| *Appearance › Menus* | Social links: *Custom links* with the CSS classes `m-social m-social--linkedin` (or `--instagram`, `--facebook`). The icon replaces the text, which stays for screen readers |

Colors and font sizes are **not** set in the Customizer: the CSS handles them.

## Building a page

**Page structure.**

- One H1 per page: the page title, large and light, above the content box. Home page: no title (hidden by the CSS), the H1 is in the cover.
- Content = a sequence of Groups, one per section. The space between them is automatic.
- H2 is the title of a section, H3 a sub-section or the title of a card, H4 a subtitle. Never skip a level: a page made of cards (H3), such as Books, starts with an H2.
- Home page: a Cover `m-cover` followed by `m-band` groups.

**Classes** (*Block › Advanced › Additional CSS class(es)*):

| Class | Block | Effect |
|---|---|---|
| `m-cover` | Cover (H1, Paragraph, Paragraph `m-intro`) | home page header with the animated waves |
| `m-band` (+ `m-band--tint` / `--dark`) | Group | full-width section of the home page |
| `m-reveal` | Group inside a Cover | tile on a picture: label, title, `m-lead` text and button |
| `m-indepth` | Group | dark box inside the content |
| `m-card` (+ `m-card--small` / `--inline`) | Group | card; less padding / blocks side by side |
| `m-stretch` | Group | the whole box is clickable |
| `m-divided` | Group | children separated by thin lines |
| `m-center` | Group | centered content |
| `m-header` (+ `m-header--inline-mobile`) | Group | two blocks side by side, stacked on phones (`--inline-mobile`: side by side there too) |
| `m-profile` | Group | page of a software or project |
| `m-project` | Group, together with `m-profile` | page of a project |
| `m-fact` | Group, together with `m-feature` | fact of a project also shown in its card |
| `m-intro` / `m-lead` | Paragraph | opening text of a page / of a section |
| `m-eyebrow` | Paragraph | small uppercase label, with an orange dash on light backgrounds |
| `m-highlight` | inline text | emphasized text |
| `m-more` | Paragraph with a link | arrow after the link |
| `m-badge` + `m-badge--paper` / `--proceeding` / `--chapter` / `--preprint` / `--other` | Paragraph | publication type |
| `m-keyword` + `m-keyword--method` / `--field` | Paragraph | blue / orange pill |
| `m-tag` | Paragraph | small outlined label |
| `m-resgroup` + `m-resgroup--rozza` / `--noselli` / `--cangiani` / `--desimone` / `--heltai` | Paragraph | dot in the color of the research group, with a navy border |
| `m-features` › `m-feature` | Group (Grid) › Group or Paragraph | numbered items with a line on the left |
| `m-feature-full` | Group | full-width item with a line on top |
| `m-stat` | Group (number, label; or number, H3, Paragraph) | big number |
| `m-list` | Group (H3, Paragraphs) | rows separated by thin lines |
| `m-list-inline` (+ `m-list-inline--no-sep`) | Group | items on one line, with / without dots |
| `m-links` | Group (Paragraphs with a link) | numbered link rows |
| `m-contacts` › `m-contacts__office`, `__email`, `__website` | Group › Paragraphs | contact lines with icons |
| `m-icon` + `m-icon--factory` / `--school` / `--network` / `--globe` / `--landmark` / `--bulb` / `--blog` / `--slides` / `--videos` | Heading or Paragraph | icon above or beside the text |
| `m-people` › `m-people__name`, `m-people__role` | Group › Paragraphs | names and roles in two columns (software) |
| `m-button-software` + `m-button-software--source` / `--docs` / `--tutorial` | Button | fixed width, with icon |
| `m-logo-h` / `m-logo-v` | Image | horizontal / vertical logo, book cover |
| `m-img-v` / `m-illustration` | Image | small image beside the text / framed diagram |
| `m-details--l` / `--m` / `--s` | Details | accordion size |
| `m-showmore` | Details, right after a grid or group | *Show more* / *Show less* pill |

**Other choices.**

- Grid columns are set in the editor (*Grid block › Columns*); the CSS turns them into 2 on tablets and 1 on phones.
- Avoid colors, font sizes and spacing set in the block sidebar: use a class, so the page stays consistent with the rest of the site.

## Accessibility

The site belongs to a public institution, so it has to meet WCAG 2.1 AA. The CSS and the patterns take care of colors, focus and hidden texts; what follows depends on who writes the page.

**Images.** The alternative text goes in the block sidebar (*Alternative text*), in English and without "image of".

| Image | Alternative text |
|---|---|
| Logo | `ACRONYM logo` |
| Book cover | `Cover of the book Title` |
| Portrait | `Portrait of Name Surname` |
| Diagram | one sentence on what it shows |
| Background of a Cover, thumbnail beside its own title | empty |

**Links.** The text must make sense by itself. When the visible text is short or repeated, the rest goes in a hidden text, read only by screen readers:

```html
Read more<span class="screen-reader-text"> about ACRONYM</span>
```

- Keep the space at the start of the hidden text.
- A link that opens in a new tab ends with ` (opens in a new tab)`, also in the hidden text. Email links do not need it.
- In the publications the CSS adds this notice by itself.
- The hidden text is part of the link: to change it, use *Options (⋮) › Code editor*.

**Other content.**

- Every `<iframe>` (map, video) has a `title` that says what it is, such as `title="Map of SISSA, Via Bonomea 265, Trieste"`.
- Do not write text in orange, and do not use color alone to say something.
- Before publishing, go through the page with the *Tab* key: every link must be reachable and its outline visible.

## Search engines

Titles and descriptions are in the *SEO* box below the editor. Fill them in for every new page and project:

- **Meta Title**: 19–49 characters, without the name of the site, which the plugin adds. It does not change the title on the page. For an acronym, add what it is: `PINA: Scientific Machine Learning in Python`.
- **Meta Description**: 110–155 characters, one or two sentences on what the page is about, different for every page.

Without a description the plugin writes one from the text of the page. It cannot do so for the lists of projects, so there it must always be written by hand.

## Everyday updates

| Section | How it works | To add an item |
|---|---|---|
| Software | One page per software (parent: *Software*) and a list of cards | New page from `software-page`, then a `software-card` in the list |
| Projects | WordPress posts in five categories; the lists update by themselves, newest first | See below |
| Books | Cards on one page | `book-card` in the list, then add the cover |
| News | Cards on one page, linking to sissa.it | `news-card` at the top of the list, then update the *Latest news* pattern (home) and the sidebar widget |
| Publications | TablePress table; home and sidebar update by themselves | See below |
| Charts | *Custom HTML* blocks | Change the values in the block, as explained in its first comment |

**Placeholders.** The patterns for software, books and news repeat the name of the item in the hidden texts and in the alternative texts (`ACRONYM`, `Title of the book`, `Title of the news`). Paste the pattern in the *Code editor* and replace **all** the occurrences there, before going back to the visual editor.

### Add a project

1. Create a post from the `project` pattern. Title: the acronym, or a short name if there is no acronym.
2. Write the full name in the first heading.
3. Fill in the texts and add the logo. If something is missing, delete its whole block. People are listed by name only, without roles.
4. The card in the list shows logo, title, full name, introduction and the facts with the class `m-fact`: start year and program. If there is no program, give the class to the funder instead.
5. Choose **one** category and add the tags, using the existing ones:
   - *Sectors* (orange): Naval & Marine, Manufacturing & Materials, Energy & Environment, Health & Life Sciences, Mobility & Infrastructure, Education & Public Services. A new sector must also be added to the CSS (section 24, "Sectors in orange").
   - *Methods* (blue): Reduced Order Modeling, Scientific Machine Learning, AI & Data-Driven Methods, Numerical Methods for PDEs, Computational Fluid Dynamics, Optimization & Control, Continuum Mechanics, Uncertainty Quantification & Data Assimilation.
6. Set the date to 2 January of the start year. It is not shown: it only sorts the list, newest first. If the start year is unknown, use a date in 2000, so the project goes last.
7. Fill in the *SEO* box.

To publish many projects at once, import them as *private*, not as drafts: WordPress replaces the dates of drafts with today's.

### Add a publication

1. In TablePress open the publications table, right-click row 2 › *Duplicate … › Duplicate row*.
2. Edit row 2: change the texts only, not the code around them. The year appears **twice** in its cell: `<span class="y2026">2026</span>`.
3. Different type? Copy the *Type* cell from a row of that type, or from `publications-template.csv`.
4. *Save Changes*. Home and sidebar always show the first three publications.

The number above the list (`m-pubcount`) is counted by the CSS and follows filters and search. Its block must stay **after** the table, inside the same group: the CSS counts only what comes before it, then moves it to the top.

### At the start of a new year

Add the year to the filters, in the HTML block of the Publications page:

```html
<label><input type="radio" name="y-pub" id="pub-y2027"> 2027</label>
```

The CSS already covers the years 2011–2035 (section 26).

## Rebuild the site from scratch

1. Install GeneratePress, TablePress and The SEO Framework.
2. Upload the Naiv font in *Appearance › Fonts*. It is not in this repository: check its license before adding it.
3. Paste `css/additional.css`.
4. Set the permalinks (see *Site-wide settings*).
5. Create the patterns from `patterns/` (not the two sidebar files, which go in the widgets). Only `latest-news-home.html` is a **synced** pattern.
6. Create the *Software* page with its cards, and one child page per software. The *Read more* link of a card is relative: `slug/`.
7. Create a category and a page for each project type, with the same slug: `industrial-collaborations`, `european-international-research`, `national-research`, `innovation-technology-transfer`, `other-projects`. Paste `projects-list.html` into each page and choose its category in the Query Loop filters.
8. Import the latest CSV export of the publications table into TablePress, or start from `publications-template.csv`. If its ID is not 1, change `id=1` in the three publications codes.
9. Create the Books and News pages, with the cards one after another inside a Group block, and the Publications page. Then add the home and sidebar blocks. Link the "All …" buttons to their pages.
10. Add the images from the Media Library backup: they are not in this repository.

## Working in the editor

The Additional CSS is loaded in the block editor too, so a page looks there almost as on the site. **The published page is still the reference**: check with *Preview* after each change.

Different on purpose while editing:

- the title of the home page is faded, because the site does not show it;
- cards do not grow under the pointer, and clickable boxes can be edited.

Not shown in the editor: header, sidebar, footer and the publications table (only its shortcode).

Tips:

- **"Block contains unexpected or invalid content"**: do not press *Attempt recovery*. Open the *Code editor* and look for a missing or extra `</div>`, or for HTML pasted in a Paragraph instead of a *Custom HTML* block.
- **Classes are not shown on the page.** Select a block and look at *Advanced › Additional CSS class(es)*; the *List View* (Shift + Alt + O) shows the nesting of groups.
- **Group, Row, Stack, Grid** are variations of the same block, chosen in the block toolbar.
- The space between blocks comes from the CSS: do not add Spacer blocks or margins.

## Third-party files

- Social icons in the CSS: [Bootstrap Icons](https://icons.getbootstrap.com), MIT License.
- Other icons in the CSS: mostly from [Lucide](https://lucide.dev) (ISC License) and [Feather](https://feathericons.com) (MIT License), some adapted.
- Naiv font: not included; check its license before redistributing it.

## Backup

This repository is **not** a full backup: the content, images, menus and settings are only on the site. Export them with *Tools › Export*, *TablePress › Export* and the Media Library, and keep those files **out of this repository** (`backup/` is ignored by Git), because they can contain names, emails and drafts.

## Changelog

### 1.0.0 (December 2026)

- First release: the whole design in the Additional CSS, with no child theme, no custom plugins and no JavaScript.
- Block patterns for software, projects, books, news and publications; publications in a TablePress table with CSS filters and counter.
- Static charts as *Custom HTML* blocks.
- Accessible colors, keyboard focus, alternative texts and link names.
- The block editor shows the pages as on the site.
