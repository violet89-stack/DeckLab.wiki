Artwork belongs in **Device Studio → Build**, alongside the selected action's settings.

## Background, foreground and title

| Layer | Where to edit | What it does |
| --- | --- | --- |
| Background | **Background → Colour templates** | Adds a colour/finish beneath the icon |
| Foreground | **Image / icon → Choose image / icon** | Adds your image, animation or Elgato icon |
| Title | **Title**, size, colour, position, **Show title** | Controls the key's text overlay |

The background and foreground can be selected in either order. Transparent foreground pixels reveal the background. Remove a single layer with its **×**; **Reset artwork** restores the action's default visuals.

Colour templates offer **Flat, Glass, Gradient and Stroke**, with colour/tone choices. Preview them before applying or saving to **My artwork**. These controls also work on selected LCD regions.

## Built-in Elgato icons

1. Select an action and open **Choose image / icon**.
2. Set the artwork source to **Elgato icons**.
3. Search by name, filter variants and recolour monochrome icons.
4. Click to apply, or use **Dock beside deck** and drag onto a compatible control.

The catalogue contains **1,241 icon names/variants**. Multicolour icons retain their original explicit colours. The **+** saves an optional rendered copy to **My artwork**, where favourites and recent items are available.

## Your artwork and icon packs

Upload PNG, JPEG, GIF or WebP images. Readable `.sdIcons`, `.streamDeckIconPack`, ZIP and extracted icon-pack folders can be imported. An extracted pack uses its manifest/index and icon files; try `examples/decklab-demo.streamDeckIconPack`.

Search library entries by name, pack or tag. Favourite frequently used artwork and use **Dock beside deck** for drag-and-drop placement.

Simple SVGs are validated and rasterized during supported pack import. Complex or externally referenced SVGs may need conversion first. Import support does not extend to protected packages.

## Animation

Directly placed supported GIF/WebP artwork can remain animated in the preview. Direct placement preserves GIF bytes for profile export.

The **asset creator produces static PNGs**. Opening a GIF in that editor creates a still-image result. Keep the animated source and place it directly when you want animation.

**Built-in sample:** version 1.3.11 adds **Built-in samples → Neo Dino Runner**, a bundled animation that works offline. See [LCDs, dials and Neo](LCDs-Dials-and-Neo).

## Create or edit a static asset

Use **Create / edit asset** on the selected action. Adjust image/text, colour, fit, zoom and position, and choose state A or B where applicable. Apply the result or save it to the artwork library.

A colour-template background stays separate from the foreground asset. Editing B artwork does not itself add state-toggle behaviour to a single-state action. Safe-area overlays are editing guides and are not exported or hardware-validated.

## Keep a backup

**My artwork → Export** saves the library to `decklab-artwork.json`. Use **Import** there to restore it. The library is local to the browser/origin; clearing browser data can remove it. Removing a library entry leaves already placed artwork intact.

Next: [Saving and exporting](Saving-and-Exporting) · [Licences and credits](Licences-and-Credits).
