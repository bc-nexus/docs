# BC Nexus Docs (docs.bc-nexus.de)

Public help pages for the BC Nexus Business Central extensions, built by GitHub Pages (Jekyll) from
this repo `bc-nexus/docs` (public!). Custom domain via `CNAME` → `docs.bc-nexus.de`.

- **Public repo:** never put customer names, customer data, tenant details, internal notes, prices
  under negotiation or anything from Markus' employer here. Screenshots only from BC Nexus sandboxes
  with CRONUS data.
- One folder per app: `<app>/index.md` (English, primary) and `<app>/de/index.md` (German, "Sie").
  Front matter: `layout: default`, `lang`, `alt` (URL of the other language), `title`, `description`.
- Sources: user guide `docs/anleitung.md` in the app repo; UI captions from the app's XLF/source.
  Keep both languages in sync when a feature changes.
- Layout `_layouts/default.html`, styles `assets/style.css` (colors as in the DMT datasheet:
  navy #163C61, teal #3C9A87).
- Git identity `Markus Gründl <markus.gruendl@bc-nexus.de>`, GitHub account `bc-nexus` only.
  Commit/push only when Markus asks. Talk to Markus in German, "du".
