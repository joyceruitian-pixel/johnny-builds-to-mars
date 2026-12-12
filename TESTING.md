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
