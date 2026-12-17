# Visual Canvas

A freeform board in one HTML file for laying out tools, notes and AI models as cards you can drag, pan and zoom. Built by HumanLup.

**Status:** experiment. **Stack:** plain HTML, CSS and JavaScript in `index.html`. No dependencies, no build step.

![Visual Canvas on a laptop: cards, sticky notes and a stack diagram on a dot grid](docs/screenshots/desktop-1280.png)

<img src="docs/screenshots/mobile-390.png" alt="Visual Canvas on a phone" width="260">

It is not a list or a dashboard. It is a board that helps you see how everything connects.

## Run it

```bash
git clone https://github.com/localwolfpackai/visual-canvas.git
cd visual-canvas
python3 -m http.server 3000
```

Then open `http://localhost:3000`. Any static server works (`npx serve .` does the same job).

## Using it

- **Pan**: drag the background.
- **Zoom**: scroll wheel, toward the cursor.
- **Move**: drag any card or sticker. Cards snap to a 12px grid.
- **Toolbar**: add a card, sticky note, section label or AI model sticker. Reset puts the view back.
- **Minimap**: bottom right, shows where you are on the board.
- **Saving**: the board saves itself in the browser (`localStorage`). Clear, or `Cmd+Shift+R`, wipes it back to the starter board.
- **Shortcuts**: `Cmd+0` reset view, `Cmd+=` zoom in, `Cmd+-` zoom out (`Ctrl` on Windows).

It runs offline and respects `prefers-reduced-motion`.

On a phone you can drag to pan and move cards, and the toolbar scrolls sideways. There is no pinch to zoom yet.

## Roadmap

- **File export**: save a board to a file and load it back.
- **Connector lines**: draw relationships between cards with draggable curves.
- **Image cards**: drop images onto the canvas as a new card type.
- **Grouping**: select multiple cards and move them as a cluster.
- **Search**: find cards by content across a large canvas.

## License

MIT, HumanLup
