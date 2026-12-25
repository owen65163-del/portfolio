# Hanwen Zhang — Portfolio

Updated static portfolio, ready for GitHub Pages. No build step, package installation, API key, or backend is needed.

## What changed
- Added three projects to the Work index, ordered numerically from P1 to P10: P8 TreeTest Studio, P9 CardSort Studio, and P10 UTM Bike Share.
- Added original SVG concept illustrations, individual project pages, and direct links to the live projects.
- Extended filtering, search, comparison, route aliases, glossary, and the project navigation series to support all ten projects.
- Restored the original home-page composition without a Recent work section; preserved the geometry loop, photo hover transitions, and other original visuals.
- Fixed local file navigation and inlined the original navigation icons so they work without an HTTP origin.

## Preview locally
Keep all files and subfolders together and open `index.html` in a browser. Local links now point directly to page files, while hosted navigation keeps its directory URLs. Play animations is the default for local and hosted previews. Reset display settings also restores Play animations. Previous cached system defaults are migrated once; explicitly reduced motion is preserved. Use Display settings → Animation to choose Play animations, Follow system settings, or Reduce motion. For a full web-server preview (including features that need an HTTP origin), serve the extracted folder with a static web server.

## Deploy or update on GitHub Pages
1. Extract the contents of this ZIP.
2. Back up your current portfolio repository.
3. Copy the extracted files and folders into the repository's publishing root, with `index.html`, `styles.css`, `portfolio.js`, and `.nojekyll` at that root. Keep the `assets`, `work`, `contact`, and `my-story` directories intact. Merge or replace corresponding website files rather than deleting unrelated repository content.
4. Commit and push to the branch already used by GitHub Pages.

All internal routes are relative, so the portfolio can be hosted at a GitHub Pages project URL.

The three new project covers are original concept illustrations, not screenshots or data visualizations of actual study results. The linked projects remain hosted in their own repositories.
