# Curated Collections Omeka Documentation

Source for the Curated Collections Omeka Documentation, a help guide for Curated Collections and Omeka-S users, published via GitHub Pages with the [Just the Docs](https://just-the-docs.com) theme.

**Live site:** https://nikidds29.github.io/curated-collections-omeka-documentation/

## Structure

The guide has four sections:

| Section | Landing page | Pages |
| --- | --- | --- |
| 1. Before you start | `docs/1-00-before-you-start.md` | `1-01` to `1-04` |
| 2. Using Omeka-S to manage your digital collection | `docs/2-00-using-omeka-s.md` | `2-01` to `2-11` |
| 3. Managing research data | `docs/3-00-managing-research-data.md` | `3-01` to `3-08` |
| 4. Downloads | `docs/4-00-downloads.md` | `4-01` |

### The sidebar is flat

Nothing is nested in the sidebar, so no page is ever hidden under a collapse/expand arrow. The sections show up through numbering instead: each section landing page is titled with its number (for example `2. Using Omeka-S to manage your digital collection`), and each page is titled with its section and position (for example `2.4 Adding items`). Each landing page lists its pages under "In this section". Update that list when you add, remove or rename a page.

Don't add `parent:`, `grand_parent:` or `has_children:` to any page, as that nests pages in the sidebar.

### Filenames and nav_order

Every page's filename starts with its section number and its position in that section: `2-04-adding-items.md` is the fourth page in Section 2. Listing the `docs/` folder therefore shows the pages in the order they appear in the guide.

The sidebar order comes from `nav_order`, which is the section number times 100 plus the page's position:

| Page | Filename | Title | `nav_order` |
| --- | --- | --- | --- |
| Home | `index.md` | Home | 1 |
| Section landing page | `2-00-using-omeka-s.md` | 2. Using Omeka-S to manage your digital collection | 200 |
| Page in a section | `2-04-adding-items.md` | 2.4 Adding items | 204 |
| Page grouped under another page | `3-05a-care-principles.md` | 3.5.1 CARE principles | 305.1 |

Pages grouped under another page (the Indigenous data governance pages 3.5.1 to 3.5.3) add a letter to the filename and a decimal to `nav_order`, so they sit straight after their main page without being nested.

Example front matter:

```
---
layout: default
title: "2.4 Adding items"
nav_order: 204
---
```

### Folder layout

```
index.md                                     Home page
_config.yml                                  Site settings (theme, title, baseurl)
docs/
  1-00-before-you-start.md                   Section 1 landing page
  1-01-introducing-curated-collections.md
  1-02-from-dataset-to-digital-collection.md
  1-03-research-data-management.md
  1-04-rdm-plan-template.md                  Word version in downloads/
  2-00-using-omeka-s.md                      Section 2 landing page
  2-01-installing-and-setting-up-omeka-s.md
  2-02-getting-started.md
  2-03-users-and-roles.md
  2-04-adding-items.md
  2-05-adding-media.md
  2-06-geolocation-mapping.md
  2-07-controlled-vocabularies.md
  2-08-data-cleaning.md
  2-09-csv-import.md
  2-10-search-and-query.md
  2-11-building-your-public-site.md
  2-99-file-sideload.md                      Hidden (module not in the standard installation)
  3-00-managing-research-data.md             Section 3 landing page
  3-01-making-your-data-fair.md              PDF version in downloads/
  3-02-linked-open-data.md
  3-03-copyright-and-licensing.md
  3-04-ethics-privacy-and-sensitive-data.md  Draft
  3-05-indigenous-data-governance.md
  3-05a-care-principles.md
  3-05b-austlang-language-groups.md
  3-05c-cultural-rights.md
  3-06-persistent-identifiers.md
  3-07-ro-crate-digital-preservation.md      Outline
  3-08-ai-use-and-acknowledgement.md         Outline
  4-00-downloads.md                          Section 4 landing page
  4-01-pre-publication-checklist.md          PDF version in downloads/
  images/                                    Screenshots and figures
downloads/
  CC-RDM-Plan-Template.docx                  Word version of page 1-04
  CC-Pre-Publication-Checklist.pdf           PDF version of page 4-01
  CC-FAIR-Data-Access.pdf                    PDF version of page 3-01
scripts/
  build_rdm_docx.js                          Rebuilds the RDM template Word file (not published)
```

All guide pages live in the `docs/` folder. Don't put pages at the top level of the repo: they will still appear in the sidebar, but their links and images will break.

### Hidden pages

`2-99-file-sideload.md` is hidden from the sidebar and search (`nav_exclude: true` and `search_exclude: true`) because the File Sideload module isn't part of the standard Curated Collections installation. No public page links to it. To hide any other page, add the same two lines to its front matter.

### Pages in progress

Sections still to be written are marked **✏️ Content needed**. Places where a screenshot is needed are marked **🖼️ Image needed** (currently only page 2.11).

## Adding a new page

1. Decide which section the page belongs in and where. Create a Markdown file in `docs/` named with the section number and position, for example `2-12-your-page-name.md`.
2. Add front matter with a numbered `title` (for example `"2.12 Your page name"`) and a matching `nav_order` (for example `212`).
3. To slot a page between two existing ones, renumber the later pages in that section (filename, title and `nav_order`) and update any links to them.
4. Add the page to the "In this section" list on its section's landing page, and to the right section table in `index.md`.
5. Put screenshots in a folder under `docs/images/` and reference them with a description, for example `![Description of the screenshot](images/your-folder/your-file.png)`.
6. Link to other pages using their `.md` filename, for example `[CSV import](2-09-csv-import.md)`. GitHub Pages converts these to working links.
7. Commit or upload the changes. The live site rebuilds automatically within a minute or two.

## Updating the downloads

- **RDM plan template (Word).** The Word file is built from `docs/1-04-rdm-plan-template.md`. When you change that page, rebuild it with Node.js:

  ```
  npm install docx
  node scripts/build_rdm_docx.js docs/1-04-rdm-plan-template.md downloads/CC-RDM-Plan-Template.docx
  ```

  Or edit the Word file directly and upload it with the same filename.
- **PDFs.** The PDFs are made from the same source documents as pages 3-01 and 4-01. When you change either page, update and re-upload the matching PDF with the same filename so the download links keep working.

## If the structure changes

- **Renaming a file** changes that page's URL. Search the repo for the old filename and update every link to it.
- **Renumbering pages** means updating the filename, the number in the title and `nav_order` together.
- **Renaming the repository** changes the live address. Update `baseurl` in `_config.yml` and the live site link above to match.
- **Deleting a page** leaves dead links on any page that linked to it. The site doesn't warn about broken links, so check by eye.
