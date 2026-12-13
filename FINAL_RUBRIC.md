# Final MindDo.AI rubric audit

Local audit on December 12, 2026. “YES” means the source and the running local website supplied evidence. It does not claim physical-device or child testing. Public deployment was checked after the local audit.

| # | Official question | Status | Implementation evidence and test | Limit |
| --- | --- | --- | --- | --- |
| 1 | Is Johnny Builds to Mars presented as a book kids can read from start to finish? | YES | `script.js` has seven story chapters, a cover, page turns, and a souvenir. The browser playthrough reached the ending. | No child reading session. |
| 2 | Does every page have something to do? | YES | Stars, supplies, garage puzzle, spaceship studio, launch, Mars finds, and backpack appear on pages 1–7 in `script.js` and `expansion.js`. Each main activity was completed in the browser. | Freehand drawing and optional dog controls are optional. |
| 3 | Does every action react with visual feedback? | YES | `script.js` updates activity meters, highlights targets, moves objects, and shows messages; `expansion.js` updates the live spaceship preview and drawing. These were observed during the local playthrough. | Physical touch was unavailable. |
| 4 | Are there clear buttons for the next and previous page? | YES | `scenePage()` in `script.js` places both buttons consistently; `polishControls()` in `expansion.js` draws custom SVG arrows. Browser navigation and page restoration were tested. | None found locally. |
| 5 | Can the reader make something for the story? | YES | The workshop in `expansion.js` saves original strokes, shapes, colors, stickers, a name, and a patch. Drawing and decorating were tested in the browser. | Stylus hardware was unavailable. |
| 6 | Does what the reader made show up again later in the story? | YES | One `rocket()` renderer in `expansion.js` reads the shared design for the workshop, completed garage, launch, Mars, ending, gallery, and PNG export. A distinctive purple “Nebula Noodle” design and its stroke were checked across scenes. | The garage shows the final design after the puzzle is complete. |
| 7 | Does the project NOT use any staccato language? | YES | Child-facing story and instructions in `script.js` and `expansion.js` use natural sentences. Copy was reviewed; no slogan fragments were found. | Short control labels remain for clarity. |
| 8 | Does the project NOT try to advertise itself to the user? | YES | The rendered cover opens straight into the story; there are no sales, pricing, testimonials, or feature-promotion sections. | None found. |
| 9 | Does the project NOT mention Parker & Pine, except as the authors of the book? | YES | Source search found one child-facing mention, “By Parker & Pine,” on the cover in `script.js`. Repeated souvenir and export branding was removed. | Documentation credits the authors separately. |
| 10 | Does the project explain only what it needs to without frequent signposting? | YES | Scenes use short activity prompts and visual hints. The workshop has short tool labels. The rendered cover, workshop, launch, Mars, and souvenir were reviewed. | Some drawing help remains for new readers. |
| 11 | Does the project NOT use any generic fonts such as Arial or Calibri? | YES | `style.css` self-hosts Fraunces and Nunito from `assets/fonts/`; the original font licenses are included. Source scan found no Arial, Calibri, Helvetica, Georgia, or Times New Roman. Browser computed Fraunces on cover and story text. | The standalone PNG exporter may use system fallback when the browser rasterizes SVG text. |
| 12 | Does the project NOT use any emojis whatsoever? | YES | Astral pictograph scan of HTML, CSS, and JS found none. Live cover, workshop, and launch text also had no astral pictographs. Navigation uses SVG icons. | Geometric text symbols are still used for stars and meter marks; these are text symbols, not emoji pictures. |
| 13 | Does the project NOT look like a basic startup project? | YES | Local screenshots show illustrated book pages, paper textures, original characters, a drawing desk, and a Mars keepsake rather than a landing page or dashboard. | Visual judgment is subjective. |

## Submission gate

**READY TO SUBMIT.** All thirteen rubric items above were checked. The public repository and GitHub Pages site were verified on December 12, 2026. The deployed cover loaded, the first star changed its activity meter to 1/5, SVG arrows and local fonts loaded, and the browser reported no console errors. Physical touch, stylus input, and real child usability remain untested.

Repository: https://github.com/joyceruitian-pixel/johnny-builds-to-mars

Deployed book: https://joyceruitian-pixel.github.io/johnny-builds-to-mars/

Selected screenshot: `submission-screenshot.png` (1280 × 800, 734,983 bytes).
