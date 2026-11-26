# Wiki for `Gcode-Conversion-Script`

:wave: Welcome to the `Gcode-Conversion-Script` wiki!

This wiki provides developer reference and design explanations for the conversion script, including conversion parameters, workflow assumptions, and supported behavior. Installation and a quick-start example are in the [repository README](https://github.com/BMDL-Silicone-DIW/Gcode-Conversion-Script#readme).

:hourglass: This wiki is still under development. New pages should be linked from `_Sidebar.md`.

---

## Collaboration Conventions

This section is for potential developers and contributors of this wiki.

### Commit Message Conventions

- Since for this wiki repo, there is only changes related to documentation (`docs` type). As a result, commit types in this wiki repo include:
  - `add`: Add a new page
  - `mod`: Modify an existing page
  - `del`: Delete an existing page
- Sometimes multiple edits are done. If there exists **a major edit** where changes for other pages are accompanied by it, **use that edit to determine the commit type** (e.g. adding a page and modifying the side bar will be treated as `add` type)
  - Otherwise, please **separate the edits into different commits**

### Page File Organization

Local folders may group related Markdown files, but do not create a chapter hierarchy in the published sidebar. Give each page a unique filename (reserve `Home.md` for the wiki landing page), and use published wiki page URLs for navigation rather than local folder paths. The [GitHub wiki filename reference](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages#about-wiki-filenames) explains how filenames determine page titles.
