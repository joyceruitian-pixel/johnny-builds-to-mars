# Johnny Builds to Mars

A seven-page interactive picture book by Parker & Pine. Johnny and his dog dream of Mars, collect safe pretend craft supplies, make a fantasy spaceship, travel through an imaginary sky, explore Mars, and discover they forgot their snacks. The project uses only HTML, CSS, and vanilla JavaScript.

## MindDo.AI requirements

1. The whole story can be read from cover to ending.
2. Every story page has an interactive activity.
3. Actions give immediate visual feedback.
4. Previous and Next buttons make navigation clear.
5. Readers make a spaceship that is personally meaningful.
6. Their own spaceship appears again in the garage, launch, Mars scene, ending, gallery, and saved picture.

The garage puzzle and stars, supplies, launch, Mars discoveries, and backpack interactions still work. The creative studio is optional: children can use its ready-made spaceship and continue without drawing.

## Creative workshop

The drawing desk offers six simple tabs:

- **Draw:** Draw on the body, window, nose, or fins with 12 colors, pencil or brush sizes, an eraser, undo and redo, optional tracing guide, and a clear confirmation. Strokes are saved as points so the original marks appear on the spaceship later.
- **Build:** Pick the spaceship silhouette, nose, fins, window, and exterior pattern. The garage puzzle also supports tapping or dragging pieces into place.
- **Decorate:** Choose body, trim, and accent colors. Add illustrated stickers, then drag them or use buttons to move, resize, turn, and remove them.
- **Name:** Type an optional fictional name, pick a playful preset, or generate one. No real name or personal details are requested.
- **Patch:** Make an optional mission patch with a shape, color, symbol, and border. It appears on Johnny, the spaceship, the Mars flag, and the final souvenir.
- **Dog:** Choose a collar, bandana, pretend space accessory, and optional nickname. The dog keeps those details in later scenes.

Stars glow when touched, supplies visibly enter the basket, pieces snap into place, and the page meter fills as readers finish an activity. Quiet visual hints help readers find the next action. The supplies found on page two appear on the drawing desk. One shared SVG spaceship renderer uses the saved design in every scene, the gallery thumbnails, and the picture export. Drawn points and sticker positions are stored as scale-independent coordinates. The souvenir downloads as a PNG using the browser itself.

## Why the creation matters

The reader does more than choose a color: they draw, assemble, decorate, and name the spaceship that carries Johnny and his dog through the story. Seeing their actual marks and choices again can make the adventure feel more special. This is an example of the **IKEA effect**, the idea that people often value something more when they helped make it.

## Saving and accessibility

Reading progress, completed activities, sound choice, current design, drawings, stickers, mission patch, dog details, and a gallery of up to eight completed adventures are saved in this browser with localStorage. Creative data has a version number and is checked before rendering. Existing progress from the older save format is kept. If storage is damaged or full, the book stays playable and gives a friendly warning when new artwork cannot be saved. The gallery can reopen a saved design, start a fresh adventure, make a variation, or delete a saved page after confirmation.

Controls have labels, visible keyboard focus, and large touch targets. Drawing uses pointer input for mouse, touch, or stylus. The garage puzzle and sticker tools have tap or button alternatives to dragging. Sound and narration are optional; visual feedback works while muted. Motion is reduced when the device requests it. The layout adapts to desktop, tablet, portrait phone, and sideways phone screens.

## Live project

- [GitHub repository](https://github.com/joyceruitian-pixel/johnny-builds-to-mars)
- [Read the deployed book](https://joyceruitian-pixel.github.io/johnny-builds-to-mars/)

## Run and publish

Open `index.html` directly, or run `python3 -m http.server 8765` in this folder and visit `http://localhost:8765/`.

For GitHub Pages, commit this folder to a repository. In **Settings → Pages**, choose **Deploy from a branch** and select the branch and root (`/`) folder. The site uses relative file paths and has no build step, server, accounts, or paid API.

## Submission screenshots

These PNGs were captured from the running website and are each under 4 MB:

- [Selected submission screenshot](submission-screenshot.png)
- [Cover](submission-cover-expanded.png)
- [Creative workshop](submission-workshop.png)
- [Personalized Mars scene](submission-mars.png)
- [Final souvenir](submission-souvenir.png)
- [Example exported adventure picture](submission-adventure-picture.png)

## Artwork and fonts

Johnny, his dog, the spaceship, the scenery, and interface icons are original SVG or CSS artwork made for this project. The paper texture is also a local SVG asset. Fraunces and Nunito are locally hosted fonts from the Google Fonts repository, each distributed under the SIL Open Font License; the license files are in `assets/fonts/`. No font loads from another website while reading.

## Known limitations

Physical touchscreen and stylus hardware were unavailable for this check. The in-app browser could not inject touch events. Narration voices vary by browser. A real child usability session was not tested. The deployed cover and first-page interaction were checked, but the full story was not replayed on the live URL. See [TESTING.md](TESTING.md) for the exact checks performed.
