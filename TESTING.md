# Testing

Tested in the local in-app Chromium browser on December 9, 2026, served from `http://localhost:8765/`. Results below describe checks actually performed. No child user testing was performed.

| Check | Result |
| --- | --- |
| First open and cover | PASS — cover, title, publisher, characters, and start button rendered. |
| Start story | PASS — opened page one. |
| Page one stars | PASS — five stars could be touched after a portrait clipping fix; completion message appeared. |
| Page one optional moon | PASS — moon interaction responded. Other optional targets are implemented but were not individually browser-tested. |
| Page two supply collection | PASS — all five supplies collected by tap then basket; tracker reached 5/5. |
| Page three puzzle | PASS — six pieces placed by tap; one piece was placed by dragging; tracker reached 6/6. |
| Page four customization | PASS — palette, dots, sticker, and name changed; name and choices survived a reload. A paw window picture was also selected and carried into the next scene. Undo, reset, randomize, and sticker movement are implemented but were not individually browser-tested. |
| Page five launch | PASS — countdown started and resolved to a flying scene. |
| Page six exploration | PASS — all five treasures and ground footprints responded. |
| Page seven ending | PASS — backpack revealed the snack joke after a text correction. |
| Souvenir | PASS — customized rocket and name appeared; SVG download completed. |
| Navigation | PASS — next pages, chapter chooser, keyboard Left arrow, replay confirmation. Previous-page controls and Return to Cover were inspected but not separately clicked. |
| Persistence | PASS — refresh restored page four and its custom rocket. |
| Audio | Mute and narration controls changed state. Audible quality and speech voice were not measured. |
| Portrait phone | Passed visual inspection at the browser's default narrow viewport. |
| Landscape tablet | Passed visual inspection at 1024 × 768. |
| Portrait tablet | Passed visual inspection at 768 × 1024 after a souvenir layout fix. |
| Reduced motion | CSS rule is present; reduced-motion browser emulation was not run. |
| Console errors | PASS — No errors in the tested interaction paths. |
| GitHub Pages | Relative paths and static files checked locally; no public deployment was performed. |
| Touchscreen hardware | NOT TESTED — Not available; mouse and pointer drag were tested. |

## Manual follow-up checklist

- [ ] Try taps and drags on a real touchscreen.
- [ ] Check narration voices and mute behavior on Safari and Android Chrome.
- [ ] Inspect the reduced-motion setting on an actual device.
- [ ] Confirm the exported SVG opens in the intended image app.
- [ ] Test the live GitHub Pages URL after publishing.

## December 12, 2026 — Iteration 1

| Check | Status | Actual result |
| --- | --- | --- |
| Cover through souvenir and restart | PASS | Completed all seven pages in an isolated browser origin, returned to cover, and confirmed restart. |
| Each primary activity | PASS | Five stars, five supplies, six puzzle pieces, customization, launch, five Mars finds, and backpack all responded. |
| Rapid repeated object taps | PASS | Ten clicks on a collected supply left the counter at 5/5; ten clicks on the first star did not block the remaining four. |
| Narration on page change | PASS | Read-aloud control changed back to Play after leaving the page. Audible speech itself was not measured. |
| New pointer capture and basket drag | PASS | Tap-then-basket and dragging a star supply into the basket both increased the counter once. |
| Pointer cancellation | NOT TESTED | A physical or emulated cancelled gesture was not performed in this round. |
| Unfinished page skip | FAIL | Next advanced from page one before any star was lit; addressed in Iteration 2. |
| Console errors | PASS | No errors reported during the audited path. |

## December 12, 2026 — Iteration 2

| Check | Status | Actual result |
| --- | --- | --- |
| Next on unfinished page | PASS | Stayed on the same page and highlighted an available object. |
| Next after activity completion | PASS | Five lit stars unlocked page two; collecting the last three supplies unlocked page three. |
| Chapter locks | PASS | Chapters 3–7 were disabled while page two had 2/5 supplies. |
| Backward and forward navigation | PASS | Returned from page three to the completed page two without losing its 5/5 supplies. |
| Activity meter | PASS | Browser accessibility state showed 0/5, 5/5, 2/5, and 5/5 at the expected points. |
| Wrong drag bounce | NOT TESTED | The animation was implemented, but a wrong drop was not performed in this round. |
| Physical touchscreen drag | NOT TESTED | No physical touchscreen was available. |
| Console errors | PASS | No errors reported in the guided-path checks. |

## December 12, 2026 — Iteration 3

| Check | Status | Actual result |
| --- | --- | --- |
| Cover visual inspection | PASS | Title, Mars, rocket, characters, and both adventure buttons were visible at the 1280-pixel browser view. |
| Story text separation | PASS | Page-one story text, completion instruction, and page dots no longer overlapped in the inspected desktop spread. |
| Character consistency | PASS | The same SVG Johnny and dog symbols remained in the inspected cover and page-one spread. |
| All scene details at every viewport | NOT TESTED | Responsive inspection follows in Iteration 4. |
| Console errors | PASS | No errors reported during cover and page-one inspection. |

## December 12, 2026 — Iteration 4

| Check | Status | Actual result |
| --- | --- | --- |
| 1440 × 900 desktop | PASS | Page one inspected; body scroll size matched viewport. |
| 1280 × 800 laptop | PASS | Page one inspected; body scroll size matched viewport. |
| 1024 × 768 landscape tablet | PASS | Page one inspected; body scroll size matched viewport. |
| 768 × 1024 portrait tablet | PASS | Page one inspected; body scroll size matched viewport. |
| 844 × 390 landscape phone | PASS | The initial 450-pixel overflow was fixed; body measured 844 × 390 afterward and all six garage pieces were placed. Studio also fit. |
| 390 × 844 portrait phone | PASS | Page one inspected with no body overflow. |
| 360 × 640 small phone | PASS | Page one and redesigned studio inspected with no body overflow; four customization tabs were opened. |
| Keyboard focus | PASS | Focus ring was visible around Previous on the sideways phone. |
| Reduced motion | PASS | Browser emulation measured a twinkling animation at 0.00001 seconds. |
| Mute and narration | PASS | Muted narration produced a visual message; unmuting activated narration; page change returned control to Play. Audible voice quality was not measured. |
| Physical touchscreen | NOT TESTED | Browser pointer testing is not physical hardware testing. |
| Console errors | PASS | No errors reported in the responsive and accessibility checks. |

## December 12, 2026 — Iteration 5

| Check | Status | Actual result |
| --- | --- | --- |
| Refresh during supplies | PASS | Reload returned to page two with 2/5 supplies; remaining supplies completed normally. |
| Refresh during puzzle | PASS | Reload returned to page three with 2/6 pieces; remaining pieces completed normally. |
| Rocket persistence | PASS | After reload, storage held palette 5, the name “Star Pup,” and two stickers; the name appeared in launch and souvenir scenes. |
| Repeated interactions | PASS | Ten unfinished Next clicks stayed on page one. Ten taps on crystal gave five unique Mars treasures in total. Ten backpack taps did not duplicate completion. Launch finished once. |
| Restart | PASS | Restart cleared stars, supplies, puzzle, treasures, launch, backpack, and ending while retaining the rocket name, palette, and muted sound setting. |
| Corrupted and unavailable storage | PASS | Controlled JavaScript checks loaded defaults from broken JSON or blocked storage and ignored duplicate IDs and an invalid future page. |
| Completed launch control | PASS | Render check showed the launch control before launch and removed it after completion. |
| Souvenir export | PASS | Browser downloaded the customized SVG file. |
| Cover screenshot | PASS | `submission-cover.png` is 1440 × 900 and 606,247 bytes, under 4 MB. |
| Touch-event drag | NOT TESTED | The in-app browser rejected touch-event injection. Mouse drag and tap alternatives passed; physical touch hardware was unavailable. |
| Console errors | PASS | None reported during the final browser playthrough. |

## Final MindDo.AI requirements

| Requirement | Status | Evidence |
| --- | --- | --- |
| Read the book from beginning to end | PASS | Browser playthrough reached the souvenir through all seven pages. No real child usability test was performed. |
| Complete every primary activity | PASS | All required stars, supplies, pieces, customization, launch, Mars treasures, and backpack interactions were completed. |
| Repeated Next presses cannot skip unfinished work | PASS | Ten Next clicks stayed on unfinished page one and showed a hint. |
| Ten taps on the same object do not break progress | PASS | Repeated star, supply, treasure, and backpack taps did not duplicate items or completion. |
| Touch dragging works | NOT TESTED | Browser touch-event injection was unavailable; mouse drag and tap-to-place worked. |
| Returning to earlier pages preserves activities | PASS | Returned from page three to page two with 5/5 supplies intact. |
| Sideways phone fits | PASS | At 844 × 390, the body had no overflow, all six puzzle pieces were placed, and studio controls were reachable. |
| Restart works | PASS | Story progress reset while customization and sound preference remained. |

Remaining checks: physical touchscreen gestures, actual child usability, Safari and Android audio voices, and a live GitHub Pages deployment are **NOT TESTED**.

## December 12, 2026 — Creative expansion

Tests below used the running site in the in-app browser. The isolated `127.0.0.1` test origin held demonstration designs; storage damage and full-storage simulations were done only there. Earlier test results above refer to the previous version.

| Check | Status | Actual result |
| --- | --- | --- |
| Original story flow | PASS | Completed stars, supplies, garage puzzle, launch, Mars discoveries, and backpack, then reached the souvenir. |
| Garage tap target | PASS | After moving its hit area, clicking a piece and the rocket outline changed the meter to 1/6. |
| Drawing and refresh | PASS | A mouse drag produced a visible saved stroke in the shared SVG preview. After reload, the stroke was still present. |
| Eraser and history | PASS | Eraser removed one stroke; Undo restored it and Redo removed it again. Clear drawing opened a confirmation dialog, which was canceled. |
| Shape and color choices | PASS | A round silhouette and purple body appeared selected and changed the preview. |
| Stickers | PASS | Added a heart sticker, enlarged and rotated it, used Undo and Redo, and dragged a sticker to a new saved position. Direction buttons were added after this check and have not been separately clicked. |
| Name, patch, and dog | PASS | Entered “Nebula Noodle,” selected a shield and paw patch, and chose a blue bandana and antenna. The selected controls and preview updated. |
| Same spaceship across story | PASS | The name and drawn stroke were present in launch, Mars, the snack ending, and the souvenir. On Mars, three stickers and the custom flag patch were present. The dog accessories were visible in the Mars and souvenir screenshots. |
| Story picture export | PASS | The browser downloaded `my-mars-adventure.png`. The PNG was opened and visibly included the custom drawing, purple spaceship, heart sticker, fictional name, and paw patch. |
| Gallery | PASS | Saved a completed adventure, reopened it with the drawn stroke and name, created another design, and saw three saved cards after a reload. The later multi-card check used a seeded completed-state fixture. |
| Damaged storage | PASS | Broken JSON in the progress, creative, and gallery keys loaded a playable cover with no console error. |
| Full storage | PASS | Simulated a storage quota error. The book stayed playable and displayed “Your story is still playable, but this browser could not save new artwork.” |
| Desktop, portrait phone, sideways phone | PASS | Visually inspected the workshop at 1280 × 800, 360 × 640, and 844 × 390. The short studio sentence left a 510-pixel scene and 143-pixel story panel on the portrait phone. |
| PNG screenshots | PASS | Captured the cover, workshop, Mars scene, and souvenir from the working site. Each PNG is under 4 MB. |
| Console errors | PASS | No errors appeared in the in-app browser logs during the expansion playthrough and screenshot checks. |
| Physical touch and stylus | NOT TESTED | No device was available. The in-app browser rejected `Input.dispatchTouchEvent`; mouse pointer input and tap alternatives were tested. |
| New sticker direction buttons | PASS | The first live check exposed an invalid position. After fixing it, the right arrow moved a sticker from SVG x = 0.0 to x = 9.0 without changing y. |
| Optional studio navigation after refresh | PASS | Clicked Next from the studio without drawing a new design, reloaded, and remained on page five. |
| Reduced motion and narration on this version | NOT TESTED | These were tested in the earlier version, but not rerun after the expansion. Their original code and CSS remain. |
| Live GitHub Pages | NOT TESTED | Files are static and use relative paths, but no live deployment was checked. |
| Real child usability | NOT TESTED | No child feedback or usability session was collected. |

## December 12, 2026 — Final audit

| Check | Status | Actual result |
| --- | --- | --- |
| Font files | PASS | Fraunces and Nunito font files and their OFL licenses are present locally. Browser computed Fraunces for cover and story headings; font and JS assets served locally. |
| Generic font and emoji source scan | PASS | No generic font family names or astral pictograph codepoints remained in child-facing HTML, CSS, or JavaScript. The rendered cover, workshop, and launch had no astral pictographs. |
| Author credit | PASS | Rendered cover showed “By Parker & Pine.” Source search found no repeated child-facing brand text. |
| SVG navigation | PASS | Previous and Next controls contained SVG arrows in the live launch scene; page turns worked in the earlier full playthrough. |
| Eight workshop viewport sizes | PASS | Browser dimensions checked at 1920 × 1080, 1440 × 900, 1280 × 800, 1024 × 768, 768 × 1024, 844 × 390, 390 × 844, and 360 × 640. No horizontal document overflow; the drawing stage and navigation remained present. A one-pixel vertical measurement came from page transition framing. |
| Other pages at all eight sizes | NOT TESTED | Earlier iteration tests covered the story pages at these sizes, but the final typography pass did not repeat every page-size combination. |
| Final screenshot | PASS | `submission-screenshot.png` was captured from the running personalized workshop at 1280 × 800. |
| Console errors during final cover, workshop, and launch checks | PASS | Browser log returned no errors. |
| Physical touch, stylus, child usability | NOT TESTED | No physical device or child session was available. |
| Public repository and Pages smoke test | NOT TESTED | This checkout has no Git remote or matching GitHub repository; there is no deployment URL to verify. |

## December 12, 2026 — GitHub Pages deployment

| Check | Status | Actual result |
| --- | --- | --- |
| Public repository | PASS | `gh repo view` reported `https://github.com/joyceruitian-pixel/johnny-builds-to-mars` as PUBLIC, with `main` as its default branch. |
| Pages build | PASS | GitHub Pages API reported the latest build as `built`; the published URL returned HTTP 200. |
| Live browser smoke test | PASS | The deployed cover opened; on page one, activating the first star changed the meter to 1/5. SVG arrows and Fraunces computed in the browser; no console errors appeared. |
| Deployed full story | NOT TESTED | The complete story was tested locally, but only a smoke test was run on the public URL. |
