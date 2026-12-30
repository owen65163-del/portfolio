# Hanwen Zhang — Portfolio

Updated static portfolio, ready for GitHub Pages. No build step, package installation, API key, or backend is needed.

## What changed
- 丁一型·修03·精1: standardized the P15 subtitle to UTM, 2026 and introduced a matching 860 × 500 concept vector illustration on the Work card and detail view. All seven original R outputs and the remainder of P15 are unchanged.
- Added P15, Does Class Size Matter? Evidence from Project STAR, under Data & Policy Research. All seven original output images are bundled in assets/project-star, with descriptive statistics, regression tables and interpretations, methodology, and policy limitations. Original results are displayed, not recalculated. The guided course notebook itself is not republished. Updated all current project counts, filters, search, comparison metadata, series links and routes to 15 projects. The three previously featured homepage cases are preserved.
- This revision is based on the supplied 丁一型稳1 archive, retaining the generation and model; the new expansion is numbered 丁一型·修02·扩1.
- Fixed P7's Play on the portfolio site action. The player is completely hidden on initial load; clicking the actual button creates an embedded YouTube iframe on the same page. Close video player removes the iframe, stops playback and hides the panel again. The separate Watch project video on YouTube button remains available.
- Removed the legacy local-file redirect to the previous published site. YouTube playback requires a valid embedding context and video permissions. Direct file previews may lack the HTTP referrer required by YouTube; use the deployed GitHub Pages site or run `python3 -m http.server 8000` from the extracted site root and open `http://localhost:8000/work/p7/` to test inline playback.
- Redesigned the homepage to match the approved Featured projects concept: P13 (market and consumer research), P11 (UX research and design), and P12 (data and policy research) appear directly after the original introduction, with their concept covers, short summaries, and direct case-study links.
- Kept the original two-panel geometry animation and Pause/Resume animation button beneath the featured projects, along with photo hover effects and the existing motion-accessibility settings. The View all 14 projects button opens the Work index. The homepage cards are supplementary links, not additional Work entries.
- Added Internship Project to the Work filters. P14 now belongs to both Market & Consumer Research and Internship Project, with one card and shared comparison metadata. All other assignments and P1–P14 order are unchanged.
- P5 now has three actions: View participation letter, Open project results on Google Drive, and Preview project results. The preview opens inline on the P5 page using the shared document preview component.
- The prior ZIP contained a version-named top-level folder (Hanwen Portfolio 丁一型稳1). The current ZIP uses the revision name above. Copy the contents of that folder, not the folder itself, into the GitHub Pages publishing root.
- Added P14 The Borgen Project: Media Outreach Strategy (2026 internship), categorized under Market & Consumer Research and clearly marked Internship Project. The new case introduces the organization, summarizes the media outreach package and separates produced materials from the proposed placement goal. It includes the original PDF on Google Drive and the organization’s official website.
- P5 now offers View participation letter and View project results side by side, with the final SpaceHACK presentation on Google Drive and a brief summary of the team’s findings and recommendations.
- The Work grid, search, comparison, routes and project navigation now cover P1–P14 in numerical order.
- Added a Credentials page and navigation entry (desktop, mobile and footer), with two Imperial College London course certificates via Coursera, certificate previews and official verification URLs, and the ASU SpaceHACK participation letter in Geospatial Analytics.
- Moved the original P5 Drive letter into Credentials and linked to it from the P5 case; added related math credentials to P12. P1–P13 remain in the original numeric order, with their four project categories unchanged.
- Restored numerical project ordering (P1–P13) in the Work grid and list while preserving the existing four category filters and all project assignments.
- Reorganized all 13 projects into Market & Consumer Research (P13, P6), UX Research & Design (P11, P10, P8, P9, P4 including Part B), Data & Policy Research (P12, P2, P5), and Visual Design & Media (P1, P3, P7). The Work grid/list, topic filters, case-study labels, search and comparison metadata now use the new categories; existing project IDs, links and numeric series navigation are unchanged.
- Added P13 Half Magic Beauty: Marketing Communications Campaign (CCT 302), with an original concept illustration, competitive analysis, audience segments, proposed campaign strategy and evaluation targets. Only the presentation is linked and previewed on Google Drive; the written report is not included. The Work index, filters, comparison, routes and project navigation cover P1–P13.
- Added P12 Female Secondary School Enrollment and Adolescent Fertility (ECO 411), an R-based econometric research case. The original presentation is linked and previewed on Google Drive, following the existing project document pattern; the detailed paper is not part of the website. The project index, search, filters, comparison, routes, and series navigation now cover P1–P12.
- Added P11 Mississauga Recreation Redesign to the Work index. P11 includes an original concept illustration, a summary of the individual discovery study and team card sort/tree test, evidence-led design decisions, and the link to the coded project. The three source reports are not included.
- All project entries (including both P4 parts) now share the same case-study layout: original vector concepts, a project summary and resource actions, a short research/design workflow, an overview, digital-literacy tools, context, and related projects.
- Refined the P7 cover with evenly proportioned portrait frames; fixed all SVG cover ratios at 860 × 500 in both grid and list views.
- Added eight vector concept illustrations for P1–P7 and P4 Part B, matching P8–P10; the Work index displays the same cover for each case.
- Preserved the original documents, previews, video controls, and artwork; standardized the P10 subtitle as UTM, 2026.
- Extended filtering, search, comparison, route aliases, glossary, and the project navigation series to support all thirteen projects.
- Restored the original home-page composition without a Recent work section; preserved the geometry loop, photo hover transitions, and other original visuals.
- Fixed local file navigation and inlined the original navigation icons so they work without an HTTP origin.

## Preview locally
Keep all files and subfolders together and open `index.html` in a browser. Local links now point directly to page files, while hosted navigation keeps its directory URLs. Play animations is the default for local and hosted previews. Reset display settings also restores Play animations. Previous cached system defaults are migrated once; explicitly reduced motion is preserved. Use Display settings → Animation to choose Play animations, Follow system settings, or Reduce motion. For a full web-server preview (including features that need an HTTP origin), serve the extracted folder with a static web server.

## Deploy or update on GitHub Pages
1. Extract the contents of this ZIP.
2. Back up your current portfolio repository.
3. Copy the extracted files and folders into the repository's publishing root, with `index.html`, `styles.css`, `case-studies.css`, `portfolio.js`, and `.nojekyll` at that root. Keep the `assets`, `work`, `contact`, `my-story`, and `credentials` directories intact. Merge or replace corresponding website files rather than deleting unrelated repository content.
4. Commit and push to the branch already used by GitHub Pages.

All internal routes are relative, so the portfolio can be hosted at a GitHub Pages project URL.

P1–P15 project covers are original concept illustrations. P15’s supplied R visualizations remain in the project evidence. The linked projects remain hosted in their own repositories.
