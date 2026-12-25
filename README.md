# Hanwen Zhang — Portfolio

Updated static portfolio, ready for GitHub Pages. No build step, package installation, API key, or backend is needed.

## What changed
- Added P11 Mississauga Recreation Redesign to the Work index, ordered numerically from P1 to P11. P11 includes an original concept illustration, a summary of the individual discovery study and team card sort/tree test, evidence-led design decisions, and the link to the coded project. The three source reports are not included.
- All ten project entries (including both P4 parts) now share the same case-study layout: original vector concepts, a project summary and resource actions, a short research/design workflow, an overview, digital-literacy tools, context, and related projects.
- Refined the P7 cover with evenly proportioned portrait frames; fixed all SVG cover ratios at 860 × 500 in both grid and list views.
- Added eight vector concept illustrations for P1–P7 and P4 Part B, matching P8–P10; the Work index displays the same cover for each case.
- Preserved the original documents, previews, video controls, and artwork; standardized the P10 subtitle as UTM, 2026.
- Extended filtering, search, comparison, route aliases, glossary, and the project navigation series to support all eleven projects.
- Restored the original home-page composition without a Recent work section; preserved the geometry loop, photo hover transitions, and other original visuals.
- Fixed local file navigation and inlined the original navigation icons so they work without an HTTP origin.

## Preview locally
Keep all files and subfolders together and open `index.html` in a browser. Local links now point directly to page files, while hosted navigation keeps its directory URLs. Play animations is the default for local and hosted previews. Reset display settings also restores Play animations. Previous cached system defaults are migrated once; explicitly reduced motion is preserved. Use Display settings → Animation to choose Play animations, Follow system settings, or Reduce motion. For a full web-server preview (including features that need an HTTP origin), serve the extracted folder with a static web server.

## Deploy or update on GitHub Pages
1. Extract the contents of this ZIP.
2. Back up your current portfolio repository.
3. Copy the extracted files and folders into the repository's publishing root, with `index.html`, `styles.css`, `case-studies.css`, `portfolio.js`, and `.nojekyll` at that root. Keep the `assets`, `work`, `contact`, and `my-story` directories intact. Merge or replace corresponding website files rather than deleting unrelated repository content.
4. Commit and push to the branch already used by GitHub Pages.

All internal routes are relative, so the portfolio can be hosted at a GitHub Pages project URL.

The project covers are original concept illustrations, not screenshots, actual model drawings, maps of real study areas, or data visualizations of actual study results. The linked projects remain hosted in their own repositories.
