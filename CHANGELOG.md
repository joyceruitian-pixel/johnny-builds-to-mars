# Changelog

## December 9, 2026

- Created the complete seven-page interactive storybook, cover, and souvenir.
- Drew reusable SVG characters and a persistent customizable pretend rocket.
- Added supply collection, rocket puzzle, launch countdown, Mars discoveries, narration, sound effects, keyboard navigation, local progress, and SVG export.
- Fixed portrait scene clipping so stars and other objects remain reachable.
- Moved the snack punchline until after the backpack is opened.
- Fixed live rocket-name updates, global mute behavior, and mobile and portrait-tablet souvenir layouts.
- Enlarged customization touch targets and kept all portrait-scene star targets reachable.

## December 12, 2026 — Iteration 1: Functional audit and bug fixes

- **Supply and puzzle dragging:** The earlier pointer code did not capture the active pointer or handle cancellation, so a gesture interrupted outside the scene could leave an item selected. Dragging should end cleanly. Added pointer capture, a cancellation path, generous coordinate-based drop areas, and cleanup of temporary transforms. Verified a tap-then-basket collection and a drag into the basket in the browser.
- **Saved activity lists:** The loader accepted duplicate valid IDs, which could make progress counts wrong if stored data was damaged. The loader now removes duplicates. Verified the ordinary five-supply path before the change; damaged storage is scheduled for Iteration 5 testing.
- **Repeated collection:** The basket handler now checks whether a selected supply was already collected before adding it. Ten repeated taps on a collected supply left the counter at 5/5 in the browser.
- **Audit finding for Iteration 2:** Next could advance from page one with no stars lit. The expected behavior is to guide the child to finish the main activity first.

## December 12, 2026 — Iteration 2: Child-friendly interactions

- **Page progression:** Next previously skipped unfinished activities. It now keeps the child on the page, highlights the next useful object with an illustrated hand, and becomes gold when the main activity is complete. Verified that an unfinished page stayed put and that lighting all five stars unlocked Next.
- **Chapter selection:** The overview previously allowed a jump to any chapter. It now shows later chapters as locked until earlier main activities are complete. Verified that chapters 3–7 were locked while page two had only 2/5 supplies.
- **Activity feedback:** Added a small illustrated activity meter and updated the page text after success. Verified it changed from 0/5 to 5/5 on page one and from 2/5 to 5/5 on page two.
- **Drag guidance:** Selected objects now highlight the basket or rocket outline. An incorrect drop gives a brief bounce back. The unfinished Next arrow stays clickable so it can show a hint. Verified tap collection and drag collection after the gesture changes; interrupted gestures remain untested on physical touch hardware.

## December 12, 2026 — Iteration 3: Illustration and book polish

- **Cover:** The cover was clear but visually flat at desktop size. Added a subtle bookbinding frame, an orbital trail around Mars, and refined shadows while preserving Johnny, the dog, and the rocket. Verified the rendered cover at the browser's 1280-pixel view.
- **Reading panel:** The story text, instruction, and progress dots previously crowded each other at the bottom of the desktop view. Added more paper space and bottom padding, a small page ornament, and calmer type spacing. Verified page one rendered with clear separation between all three elements.
- **Scene depth:** Added illustrated foreground marks, rugs, books, bunting, terrain strata, and small completion sparkles as pointer-free SVG layers. This keeps the original artwork interactive while giving each scene more depth. The page-one spread was visually inspected; every new detail was not individually inspected at every size in this round.
- **Souvenir and controls:** Refined the paper colors, shadows, and customization tray. These style changes remain to be checked across the required viewports in Iteration 4.

## December 12, 2026 — Iteration 4: Responsive design and accessibility

- **Sideways phone:** At 844 × 390, the book forced a 450-pixel height, so its top could scroll out of sight and hide puzzle pieces. Removed the minimum height, tightened the short-screen reading panel, and moved puzzle pieces lower in that orientation. Verified 844 × 390 had no body overflow and all six pieces were placed there.
- **Small-phone customization:** At 360 × 640, the old tray showed only colors until it was scrolled. Added four large icon tabs for colors, markings, stickers, and naming, and widened the rocket composition in portrait. Verified all four tabs and their controls in the browser at 360 × 640; rechecked the studio at 844 × 390.
- **Safe areas and control sizing:** Adjusted top and bottom controls for device insets and enlarged the short-screen puzzle hit areas. Verified visible keyboard focus and no document overflow at the requested screen sizes.
- **Audio and motion:** Verified the muted read-aloud button gave a visual message, narration started when unmuted and stopped on a page turn, and reduced-motion emulation shortened a twinkling animation to 0.00001 seconds.

## December 12, 2026 — Iteration 5: Persistence and final polish

- **First constellation star:** Ten taps missed the first star because the chapter label covered its hit area at the desktop viewport. Moved the star into clear space and made the label ignore pointer input. Verified the saved constellation reached 5/5 after tapping that star.
- **Launch completion:** A zero-size launch button remained keyboard focusable after the rocket flew. The completed scene now omits that control. Verified both pre-launch and completed markup with a state-based rendering check.
- **Storage recovery:** On damaged saved data, duplicate activity IDs could make counts misleading, and an old saved page could be ahead of the earliest unfinished activity. The loader removes duplicate IDs and restores the first unfinished page. Verified corrupted JSON, unavailable storage, duplicate IDs, and an invalid future page in a controlled JavaScript environment.
- **Session cleanup:** Added cleanup for page-turn, toast, and status timers on page exit. Narration is treated as a temporary session state while the choice to use it is saved. Rocket-name undo now records one edit session instead of every typed character. Verified script syntax; timer behavior was also exercised during the browser playthrough.
- **Final playthrough:** Completed the story with page gates, repeated-tap checks, refreshes during supplies and the puzzle, persistent rocket customization, SVG export, cover return, and restart. Restart cleared story activity and kept the rocket name, palette, and sound preference. No console errors appeared.
- **Submission image:** Captured [submission-cover.png](submission-cover.png), a 1440 × 900 PNG of the finished cover at 606,247 bytes.

## December 12, 2026 — Creative expansion

- Added a drawing desk with 12 colors, pencil and brush sizes, an eraser, undo and redo, a tracing guide, and a clear confirmation. Original strokes stay on the spaceship in later scenes.
- Added illustrated shape choices, more patterns, movable and adjustable stickers, name presets, and a random fictional name maker. The existing garage puzzle remains playable.
- Added an optional mission patch and dog accessories. The patch appears on Johnny, the spaceship, the Mars flag, and the souvenir; the dog's chosen details appear through the story.
- Reused one spaceship renderer for the workshop, garage completion, launch, Mars, ending, gallery, and PNG export. The drawing and stickers use scale-independent coordinates.
- Added **My Space Adventures**, a local scrapbook for up to eight completed designs, with reopen, variation, new adventure, and confirmed deletion.
- Fixed the garage puzzle's covered tap target, shortened the studio story text on phones, and added tested arrow buttons so stickers can be moved without dragging.
- Captured real website PNGs for the expanded cover, workshop, personalized Mars scene, and final souvenir.

## December 12, 2026 — Final audit and submission polish

- Replaced generic visible fonts with locally hosted Fraunces and Nunito, including their license files.
- Changed the cover credit to “By Parker & Pine” and removed repeated branding from the souvenir and image export.
- Removed the remaining pictograph emoji codepoints and replaced navigation, home, sound, and narration glyphs with original SVG icons.
- Improved dialog focus restoration and moved the launch chapter label away from the spaceship illustration.
- Captured `submission-screenshot.png` from the personalized drawing workshop and documented all thirteen rubric checks in `FINAL_RUBRIC.md`.

## December 12, 2026 — Public submission

- Published the project in a public GitHub repository and configured GitHub Pages from the `main` branch root.
- Verified the live cover, first activity, local font, SVG controls, and build status.
