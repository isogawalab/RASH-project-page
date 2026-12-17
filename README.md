# RASH project page

Built from [eliahuhorwitz/Academic-project-page-template](https://github.com/eliahuhorwitz/Academic-project-page-template),
matching the section layout/conventions used by [isogawalab.github.io/Video-based-Tremor-Analysis-Project](https://isogawalab.github.io/Video-based-Tremor-Analysis-Project/).

## Deploying to GitHub Pages

1. Push this folder's contents to the root of a repository (e.g. a new repo named
   `RASH-project-page`, or any repo + enable Pages on a `docs/` folder).
2. In the repo's Settings → Pages, set the source to the branch/folder containing
   `index.html`. The `.nojekyll` file is already included (required so GitHub Pages
   serves the `static/` folder as-is).
3. Your URL will be `https://<github-username-or-org>.github.io/<repo-name>/`.

## Before sharing the link publicly — remaining TODOs

- [ ] **Dataset link**: the "Dataset (RASH)" button and the Dataset section (`#dataset`)
  currently point to a placeholder. Once RASH is uploaded to its public host (Zenodo /
  Hugging Face Datasets / institutional storage / etc.), update both to the real URL.
  The dataset's own README lives at `/mnt/ssd/rin/blender_data_0727/README.md` and
  should travel with the uploaded data.
- [ ] **Domain in meta tags**: `index.html` currently assumes the URL
  `https://isogawalab.github.io/RASH-project-page/` in the Open Graph / Twitter /
  JSON-LD meta tags (search for `isogawalab.github.io/RASH-project-page` to find every
  occurrence). Update all of them to match wherever this actually gets deployed —
  these are what control link-preview rendering (see next step).
- [ ] **Check the link preview before sharing**: once deployed, paste the live URL into
  an OGP/link-preview checker (e.g. https://rakko.tools/tools/9/) to confirm the
  preview shows the actual title/description/teaser image — not leftover template
  text. (This page was already checked for literal template placeholders like
  "PAPER_TITLE" / "Lorem ipsum" at write-time — none remain — but a live preview check
  is still worth doing since it also catches crawler caching issues.)
- [ ] **Code button**: no "Code" link is included yet since the Blender generation
  pipeline isn't public. Add one (next to Paper/Supplementary/Dataset/Video) if/when
  that code is released.
