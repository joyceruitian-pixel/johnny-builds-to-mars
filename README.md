# Johnny Builds to Mars

An interactive, seven-page picture book by the fictional publisher Parker & Pine. Johnny and his dog dream of Mars, gather craft materials, assemble and decorate a **pretend** rocket, travel through an imaginary night sky, explore Mars, and discover that they forgot their snacks.

The finished cover image for the assignment is [submission-cover.png](submission-cover.png).

## Client requirements and features

- Static vanilla HTML, CSS, and JavaScript. No packages, accounts, trackers, or external services.
- Original SVG character, rocket, scene, and paper artwork. No image downloads are needed.
- One main interaction on every page, with optional discoveries. Craft supplies and puzzle pieces support tapping or dragging. Launch supports tapping or a short hold.
- Eight rocket colors, four patterns, four window pictures, five sticker types, a rocket name, undo, reset, and randomize. The design appears in later scenes and the souvenir.
- Progress, discoveries, customization, and sound preference are saved in browser local storage. Saved data is checked before use; storage failure leaves the book playable.
- Narration uses the browser's speech synthesis. Small sounds use Web Audio after a user action. Both are optional.
- The final page can download a self-contained SVG picture of the customized rocket.

## Design decisions

The book uses a continuous paper and cutout illustration style rather than separate game screens. Text stays in a paper panel, with large arrows and chapter dots. Stars, supplies, puzzle pieces, and Mars finds use gentle glow or motion cues. Every action also provides visual feedback and a short status message, so sound is never required. A quiet hint appears after ten seconds without interaction.

The rocket is the child's own creation. Choosing its colors, markings, stickers, window, and name makes it more meaningful when it reappears at launch, on Mars, on the final page, and in the saved picture. This is the **IKEA effect**: people often value something more after helping make it.

## Accessibility

The site has named buttons, keyboard focus outlines, arrow-key page navigation, tap alternatives to dragging and holding, 48-pixel navigation controls, status announcements for screen readers, and a reduced-motion CSS mode. Narration stops on page changes. The story remains usable if speech, audio, or local storage is unavailable. On phones, four large icon tabs put customization tools within easy reach. Unfinished pages guide the child to the next object before allowing the story to advance.

## Run locally

Open `index.html` directly, or serve this folder with:

```sh
python3 -m http.server 8765
```

Then visit `http://localhost:8765/`.

## Publish with GitHub Pages

Commit the files in this folder to a GitHub repository. In the repository's **Settings → Pages**, choose **Deploy from a branch**, choose the branch with these files, and select the root folder (`/`). All assets use relative paths, so a project URL works without changes.

## Known limitations

- Browser speech voices vary, and some browsers need the first narration click before sound becomes available.
- The exported picture is SVG. A viewer that does not support SVG may require conversion to PNG.
- The scene art stretches slightly on narrow portrait screens so all touch targets remain visible.
- Direct touch hardware and a real child usability session were not available for this implementation. The in-app browser also did not support touch-event injection. See [TESTING.md](TESTING.md) for tested behavior.
