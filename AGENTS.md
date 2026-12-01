# Rules for coding agents

## Pull requests

- Start your task branch from `origin/preview`. Push it often, at the latest when you stop.
- Open a pull request only when the operator asks for it, in the task or later. When the pages are finished, push
  the branch, say so and wait.
- A pull request that changes only pages is merged into `preview` by itself as soon as the build check is green.
  Opening it publishes the pages on the preview site, so a review of the text has to happen before.
- Every pull request goes against `preview`. Open one against `main` (the production site), the promotion of
  `preview` to `main` included, only when the operator explicitly asks for it.

## Page design

- **Edition note.** A device or feature that needs the complete edition says so at the top of the page, directly
  below the title:

  ```
  :::danger
  All Skalarki devices are complete edition features.
  :::
  ```

  Put the note on the index page of a folder and on every page below it. A reader who comes from a search sees only
  that one page.
- **No long pages.** Do not put a whole vendor or a whole feature on one page. Make a folder with an index page
  (`README.mdx`: overview, setup, and a table that links to the pages), one page per device or topic, and a
  `_category_.json` with label and position. Example: `docs/hardware-specific/skalarki/`.
- **Screenshots in the dark layout.** Take screenshots of SPAD.neXt in its dark layout. A bright screenshot on a dark
  page blinds the reader.
- **Images** are below `static/img/<folder>/` and are referenced as `/img/<folder>/<name>.png`, with an alt text.
- **Front matter:** every page has `title` and `description`; a page in a folder has `sidebar_position`.
- **Names:** labels of the user interface in bold, names of variables and events as code.
