# webdesignproject

## Project

This repository contains the Plume storefront mockup and the Khude Biggani activity site.
The storefront starts at `index.html` with assets and behavior in `css/` and `js/`.
Khude Biggani is under `khude-biggani/` and has its own README.

## Install, run and test

Use Python 3 for a local server. The static pages need no package install or build.
Run `python3 -m http.server 8000` from the root and open the site in a browser.
Check storefront interactions, themes and responsive layouts. Use the screenshots as visual references.
For Khude Biggani, check the affected activities and test offline behavior after loading once.

## Configuration and data

Storefront presentation and browser behavior live in the HTML, CSS and JavaScript files.
Khude Biggani keeps its web app manifest and service worker in its own directory.
Read `PLUME.md` and `khude-biggani/README.md` before changing their respective sections.

## Deployment

Serve the relevant static folder on an authorized host and preserve relative asset paths.
Check the live path and service worker scope when publishing Khude Biggani.
Verify the served pages in the browser after any authorized release.

## Hard rules

Never print, type or commit secrets, including .env contents, credentials, keys and tokens.
Back up files and data before risky edits. A clean Git tree is enough for tracked files it can restore.
Commit and push only when working in a Git repo with a remote and the owner asked or the project notes direct it.
Check the repository root and remote before staging anything. Keep private data out of diffs and logs.
