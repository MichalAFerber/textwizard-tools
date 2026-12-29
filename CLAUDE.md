# textwizard-tools

The tools behind [textwizard.us](https://textwizard.us): a tool catalog (`tools.js`) and one
browser module per tool (`features/`). It is a library with no build, no server, and no
runtime dependencies. The site installs it from GitHub as an npm package and supplies the
page, the styling, and the mounting code.

## Governing standard

This repo follows **tgwab-standards**, which is private and not copied here. In the
workspace it is at **`../tgwab-standards/`**; read `DEV-STANDARDS.md` there (`DS §N`)
rather than working from memory. The sections that matter most here are §10 (Class A: this
repo is public and MIT) and §15 (CI and the lint rule).

## Commands

- `npm ci`, with the Node version in `.nvmrc`.
- `npm run lint`: ESLint over the whole repo.
- `npm test`: Vitest. One file: `npx vitest run test/xss-lint-fixture.test.js`.
- There is no build and no deploy step here. **A merge doesn't change the site.** The site's
  lockfile pins one commit of this repo, so a change reaches visitors only when the site
  updates that pin and deploys.

## Architecture

- A tool is two things that must agree: an entry in `tools.js` and `features/<id>.js`. The
  site builds its cards, tool pages, and metadata from the catalog, so an entry with no
  module is a broken page. Emoji Copy is the one exception: its interface lives in the site,
  so its entry sets `repoPath: null` and it has no module here.
- Most modules pass their transforms to `createEditor` in `features/_editor.js`. A change
  there reaches every one of those tools.
- The package exports only `./tools` and `./features/*`. A renamed or moved module breaks
  the site's import.

## Traps

- **No tool has a test.** The only suite checks the lint rule, so a green `npm test` says
  nothing about a change in `features/`. Try the tool in a browser.
- `window.tw.toast` belongs to the site. Call it as `window.tw?.toast(...)`, or a page
  without it throws.
- Nothing may leave the visitor's device, and no runtime dependency may be added. The
  README promises both to the public.
- `test/fixtures/xss-lint-fixture.js` holds deliberate hazards, and ESLint ignores it on
  purpose. It and its test are copies from the standards repo: change them there, then copy
  them back.
