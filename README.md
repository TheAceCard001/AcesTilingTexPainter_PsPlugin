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

