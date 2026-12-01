---
title: Zensical migration TODO
---

# Zensical migration TODO

Flagged during the MkDocs → Zensical migration. Not fixed, not fabricated —
left for the author's own judgment. This file is excluded from the build via
`exclude_docs` (`**/TODO.md`).

- `docs/running-python.md` is an incomplete pre-existing stub: the page cuts
  off mid-sentence inside an unclosed Markdown link (`[Skulpt]` with no
  `(url)` part), and nothing links to it. Left as-is rather than guessing
  what the rest of the sentence/link should say. Not added to `nav:`.
- `docs/jupyter/01-inline-test-setup.md` reads like a developer scratch file
  (title "Test of Jupyter Lab Inline Setup", contains a garbled line "Rumor
  this work"), not reader-facing lesson content like its siblings in
  `docs/jupyter/`. Left on disk, not added to `nav:`, not deleted.
- `docs/sims/microsim-ideas.md` is an internal planning document (its own
  frontmatter says `status: draft-for-review`, and the body states "no sims
  have been generated yet"). Added to `exclude_docs` rather than `nav:`,
  matching the pre-existing treatment of `docs/img/cover-image-prompt.md`.
