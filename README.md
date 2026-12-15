[README.md](https://github.com/user-attachments/files/36359829/README.md)
# Tile Paint 3x3 (Photoshop UXP panel)

Substance-Painter-style tileable painting in 2D. You get a 3x3 grid of one texture; whatever you paint
on any tile (normally the centre) appears identically on all nine, including strokes that cross a tile edge.

## Install (development)
1. Photoshop 24.2+ (2023) and the **UXP Developer Tool** (Creative Cloud desktop app > All apps).
2. In Photoshop: Settings > Plugins > enable "Enable Developer Mode".
3. UXP Developer Tool > **Add Plugin** > choose `manifest.json` from this folder > **Load**.
4. Window > Plugins > **Aces Tile Painter V1.5**.

## Use
1. Pick 512 / 1024 / 2048 / 4096, click **Create 3x3 document**. The document is 3x the tile size, with a locked grid overlay layer (soft blue lines on the tile borders, optional light dim over the outer tiles). Paint on "Layer 1", not on the grid layer.
2. Paint on a normal pixel layer, centre tile. When the stroke ends, the plugin copies it to the other eight tiles.
3. **Export centre tile as PNG** crops the middle square (all layers) and saves it.
Any square, 8-bit RGB document whose width divides by 3 works: open it and click "Use active document as 3x3 tile" (top section of the panel).
4. **Changing the Tile resolution dropdown** while a tiling document is open rescales that document (see "Resolution change" below). Untick
   "Resize the open tiling document when I change this" to make the dropdown only choose the size for the next new document.

## How tiling works (research summary)
- A tileable texture repeats with period N, so pixel (x, y) and (x+N, y+M) are the same texel. A "3x3 view" is the
  same N x N texture shown nine times; the centre copy is what you export.
- Substance Painter paints into one texture set that the mesh samples repeatedly. Adobe's recommended workflow for
  tileable materials is the **Tiling Material** sample project (File > Open Sample). Painter has no separate
  "wrap strokes around the UV edge" mode (Adobe staff said so in a Dec 2023 community thread).
  I could not find official documentation of the sample project's internals, so treat that part as my understanding.
- Photoshop's own **View > Pattern Preview** shows the repeat outside the canvas but strokes are clipped at the
  canvas edge; it does not wrap them. A forum workaround is the same 3x3 idea used here.
- Photoshop gives plugins no per-dab brush hook. The only practical trigger is the `historyStateChanged` event,
  which fires when a stroke is committed. So sync happens at stroke end, not mid-stroke.

## Algorithm
Each canonical pixel (u, v) has 9 copies. After a stroke some copies differ. The copies that still agree
are the old value; the one that differs is the edit (centre tile wins ties, then edge neighbours, then corners).
That value is written to all 9. A stroke that spills into the right neighbour tile therefore shows up on the
left edge of every tile (wrap-around). Fully transparent pixels are treated as equal regardless of RGB.
`core.js` holds this logic and is unit-tested (`node test/core.test.js`).

## Undo / redo (v1.2 design)
Photoshop cannot be told "this stroke is already tiled", so earlier versions added a second history state after every stroke and
then had to guess, on undo/redo, which of the two states the user had landed on. That guessing is what looped.
v1.2 removes the guessing: after a stroke the plugin reads the result, steps Photoshop back one state, and writes the tiled
pixels as ONE state that replaces the stroke ("collapse"). History holds one fully-tiled entry per stroke, so Ctrl+Z / Ctrl+Shift+Z
are plain Photoshop undo/redo and the plugin does nothing on them. It only ever scans a state it has never seen before, so navigation
cannot re-trigger a sync. Undo cannot run back past the document setup, so the grid stays.
Fallbacks that still add a second state (and use the older hop-over logic): 4096 documents with very large strokes (over ~600 MB of
changed pixels), "Allow Non-Linear History", the explicit "Sync now" buttons, and any stroke whose predecessor state is unknown.
Logic is in `history.js`, tested against a simulated Photoshop history (`node test/history.test.js`).
Tick **Show debug log** in the panel to see every event, decision and timing; paste it back if undo still misbehaves.
If "Use Legacy Undo Shortcuts" is on (Preferences > General), Ctrl+Z toggles undo/redo by design; use Ctrl+Alt+Z.

### Undo range (v1.4)
Two things limit how far Ctrl+Z reaches, and v1.4 deals with both:
1. **The plugin wasted history.** After any fallback ("Sync now", a 4096 stroke over the byte limit, two strokes arriving before the
   scan) the document stayed in two-states-per-stroke mode for the rest of the session, because the sync state was never accepted as a
   safe base for the next collapse. That halved the usable undo range and kept the fragile hop-over logic in play. The state the plugin
   just wrote is fully tiled, so it now counts as a collapse base and the next stroke is one state again (`history.js`, `markSyncAfter`).
   `test/history.long.test.js` simulates tens of thousands of strokes (undo/redo, panel jumps, manual syncs, forced fallbacks, History-States caps of
   10 to 1000) and checks that ordinary strokes always cost exactly one state and that undoing/redoing 300 strokes needs no plugin work.
2. **Photoshop's own History States limit** (Preferences > Performance > History States, 50 by default). The **Undo** section of the panel has a
   dropdown (50 to 1000) and **Set undo steps**, which asks Photoshop to change that preference and reads it back. If your Photoshop version does
   not let plugins change it, the panel says so and tells you where to set it by hand. Each undo step at 4096 holds a lot of memory, so
   very high values are best at 1024/2048.
The line under the button shows the current limit and how many states the open document holds.

## Grid
Two ordinary layers sit above your paint layers: "Tile Grid Dim (overlay)" (light dim over the eight outer tiles) and
"Tile Grid Lines (overlay)" (four opaque lines on the tile borders). All grid controls live together in the panel's **Grid** box and
act immediately on the open tiling document:
- **Opacity** slider: sets the opacity of both grid layers.
- **Show grid lines**: shows/hides the lines layer. **Line colour (hex)**: `#RRGGBB` (also `RRGGBB` or `#RGB`); only the four thin
  line strips are rewritten, so it is instant even at 4096. Invalid input reverts to the last good colour.
- **Dim the outer tiles**: shows/hides the dim layer (built on demand if the document was created without it).
- **Rebuild grid overlay**: recreates both layers from the current settings.
Click the **colour box** next to the hex field to open a small colour picker (hue / saturation / brightness sliders, a hex field and a few preset
colours); nothing changes until you press **OK**, and **Cancel** leaves the colour as it was. (UXP panels have no native colour input, so this picker is built into the panel.)
You do not need to select a grid layer. Each change first sets the property directly, then by layer ID, and only if Photoshop still
refuses selects the grid layer temporarily and puts your previous layer selection back. The layers are no longer locked (a locked layer
was the likely reason the opacity only changed when it was selected); do not paint on them. Documents made with v1.2 (one locked
"Tile Grid (overlay)" layer) are upgraded automatically the first time you toggle lines or dim. Each grid change is one history step.

## Layer selection
Photoshop stores the layer selection in every history state and restores it when a state is re-entered. The sync steps back one state
and writes the result, so it remembers your selected layer(s) and re-applies them before the new state is committed; the grid is also built
with the paint layer already selected. The layer you paint on therefore stays selected after every stroke.

## Resolution change (v1.4)
Changing the dropdown (for example 1024 to 2048) on an open tiling document does this as ONE history step ("Tile Resolution 1024 to 2048"):
1. **Image Size** on the whole 3N canvas, so every layer (pixel, text, smart object, masks, styles) is resampled together. Enlarging uses
   bicubic smoother, reducing uses bicubic sharper. Because the whole canvas is scaled by the same factor, tile borders land exactly on the new tile borders.
2. **Re-tile from the centre.** The centre tile is resampled with real neighbours on all four sides, so it is the correct result; the outer
   canvas edge has nothing to blend with and can differ by a pixel or two. Every pixel layer is therefore rewritten as nine copies of its centre tile.
   (The normal sync is not used here: it treats the odd copy out as the edit.)
3. **Grid rebuilt** at the new size from the current panel settings (colour, opacity, lines on/off, dim on/off); your layer selection is restored.
If Photoshop refuses the resize nothing is committed and the dropdown snaps back to the real size. Locked pixel layers cannot be rewritten and are
listed in the status line. Text/shape/smart-object layers are scaled by Photoshop but, as before, are not synced. 4096 targets use band mode and
the same write rules as 4096 sync (run "Check write behaviour" once if you erase a lot there). The dropdown also follows the document when you undo a resize or switch documents.

## Button descriptions (v1.4)
Every control has a one-sentence description under it. Untick **Show descriptions** (bottom of the panel) to show each one only while you hover the
control (the text also appears as a tooltip). The choice is remembered.

## Limits
- Only **pixel layers**, 8-bit RGB. Text, shape, smart object, fill, adjustment layers and layer masks are not synced
  (rasterize first). Layer opacity/blend modes are fine.
- Speed: each sync reads the whole layer. 512/1024 feel quick; 2048 is slower; 4096 (a 12288 px document, ~600 MB per
  layer) is heavy and uses band mode. Work at 1024, export or upscale later if you can.
- Brushes larger than the tile size are not meaningful.
- Pattern Preview and Substance-style live per-dab mirroring are not possible via the plugin API.

## Verification status
`core.js`, `history.js` and `grid.js` are tested in Node (`node test/core.test.js`, `history.test.js`, `history.long.test.js`, `grid.test.js`), and `index.js` is smoke-tested against a fake Photoshop (`node test/index.mock.test.js`) covering the grid controls, colour picker, descriptions, undo-range control and resolution change (including the 4096 band path and the failure paths). The Photoshop calls (Imaging API, history suspend, history stepping, document create,
export, **Image Size, the History States preference**) were written from Adobe's UXP docs but have **not been run inside Photoshop**. If something fails, the panel
shows the error; copy it back and it can be fixed. "Check write behaviour" tests, on your version, whether region
writes overwrite pixels (needed for 4096 erasing).
