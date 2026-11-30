# RTEC Treecare tree and shrub care guides

Plain-English guides for RTEC Treecare clients: common tree and shrub problems, what they look like, and what can be done.

Live site: https://wncoakman.github.io/rtec-tree-care-guides/

Each guide has its own address, for example `#eab` (emerald ash borer) or `#bld` (beech leaf disease).

This repo is published from the RTEC PHC sales-tools package. Don't edit `index.html` here: rebuild it with
`build-sharepoint-package.py` in the `phc-treatment-planner/sales-tools` folder, copy `Web/index.html` over, then commit and push.

## Staff pages (RTEC staff only; not linked from the client site)

- `rep-guides.html`: the same guides with rep notes (talk tracks, honesty rules, objection answers).
- `course.html`: rep value-selling course (lessons, flashcards, practice quiz; scores are not saved).

These are tagged `noindex` so search engines skip them, but anyone with the link can open them. Don't send them to clients.
Copy them from `sharepoint-package/RTEC-PHC-Sales-Tools/Web/` after a rebuild, and keep the `noindex` meta tag.
