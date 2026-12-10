# Testing

Tested in the local in-app Chromium browser on December 9, 2026, served from `http://localhost:8765/`. Results below describe checks actually performed. No child user testing was performed.

| Check | Result |
| --- | --- |
| First open and cover | Passed: cover, title, publisher, characters, and start button rendered. |
| Start story | Passed: opened page one. |
| Page one stars | Passed: five stars could be touched after a portrait clipping fix; completion message appeared. |
| Page one optional moon | Passed: moon interaction responded. Other optional targets are implemented but were not individually browser-tested. |
| Page two supply collection | Passed: all five supplies collected by tap then basket; tracker reached 5/5. |
| Page three puzzle | Passed: six pieces placed by tap; one piece was placed by dragging; tracker reached 6/6. |
| Page four customization | Passed: palette, dots, sticker, and name changed; name and choices survived a reload. A paw window picture was also selected and carried into the next scene. Undo, reset, randomize, and sticker movement are implemented but were not individually browser-tested. |
| Page five launch | Passed: countdown started and resolved to a flying scene. |
| Page six exploration | Passed: all five treasures and ground footprints responded. |
| Page seven ending | Passed: backpack revealed the snack joke after a text correction. |
| Souvenir | Passed: customized rocket and name appeared; SVG download completed. |
| Navigation | Passed: next pages, chapter chooser, keyboard Left arrow, replay confirmation. Previous-page controls and Return to Cover were inspected but not separately clicked. |
| Persistence | Passed: refresh restored page four and its custom rocket. |
| Audio | Mute and narration controls changed state. Audible quality and speech voice were not measured. |
| Portrait phone | Passed visual inspection at the browser's default narrow viewport. |
| Landscape tablet | Passed visual inspection at 1024 × 768. |
| Portrait tablet | Passed visual inspection at 768 × 1024 after a souvenir layout fix. |
| Reduced motion | CSS rule is present; reduced-motion browser emulation was not run. |
| Console errors | None in the tested interaction paths. |
| GitHub Pages | Relative paths and static files checked locally; no public deployment was performed. |
| Touchscreen hardware | Not available; mouse and pointer drag were tested. |

## Manual follow-up checklist

- [ ] Try taps and drags on a real touchscreen.
- [ ] Check narration voices and mute behavior on Safari and Android Chrome.
- [ ] Inspect the reduced-motion setting on an actual device.
- [ ] Confirm the exported SVG opens in the intended image app.
- [ ] Test the live GitHub Pages URL after publishing.
