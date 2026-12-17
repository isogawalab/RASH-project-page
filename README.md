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

Live at: https://isogawalab.github.io/RASH-project-page/

## Scope

This page currently only covers what's already public: the accepted RHEUM-AI @
MICCAI 2026 workshop paper, its supplementary material (both via OpenReview), the
presentation video, and prior award/presentation history. The RASH dataset and the
Blender generation pipeline are not yet publicly released, so no "Dataset" or "Code"
links/sections are included — add them back in once those are actually released.

If you do add a Dataset section/button back later: the dataset's own README already
exists at `/mnt/ssd/rin/blender_data_0727/README.md` and should travel with the
uploaded data.

## Before changing what's live

If you edit `index.html`, paste the live URL into an OGP/link-preview checker (e.g.
https://rakko.tools/tools/9/) afterward to confirm the preview still shows the real
title/description/teaser image.
