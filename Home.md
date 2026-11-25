# Wiki for `Gcode-Conversion-Script`

:wave: Welcome to the `Gcode-Conversion-Script` wiki!

This wiki contains more detailed information about the conversion script codebase, including parameter clarification, code explanation, etc.

:hourglass: This wiki is still under development. Feel free to contribute to this wiki by adding a page! Also, do not forget to **add a link to the [side bar](./_Sidebar.md)**!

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

Since local file tree structure won't affect display of wiki on Github, we can, in the local repo for wiki, collect all the page Markdown files from the same chapter into a separate folder, or adopt any other structured form.
