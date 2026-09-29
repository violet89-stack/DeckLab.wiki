Use **Build → LCD artwork · full screen & segments** to edit display artwork. Select an action/dial separately when changing the behaviour that drives its feedback.

## Display surfaces

| DeckLab surface | Artwork arrangement | Action-layout canvas |
| --- | --- | --- |
| Stream Deck + | Full strip, 800 × 100; 4 segments | 200 × 100 per Encoder |
| Stream Deck + XL | Full strip, 1200 × 100; 6 segments | 200 × 100 per Encoder |
| GALLEON information display | Full screen, vertical split, horizontal split, or 4 independent regions | 200 × 100 per Encoder feedback region |
| Neo Infobar | One informational display surface | 232 × 50 for SDK layouts |

Artwork composition and controller assignment are separate. A full-screen background does not combine independent actions into one controller. A split background does not automatically create actions.

Transparent segment areas reveal the full-screen background; opaque fills cover it. Hide action feedback when you want to inspect the artwork beneath it. Background templates and foreground images/icons remain independently editable.

## GALLEON's four regions

| Position | Left column | Right column |
| --- | --- | --- |
| Top | Segment 1 | Segment 3 |
| Bottom | Segment 2 | Segment 4 |

The regions can be edited independently. DeckLab models two physical dials and four feedback slots. Select the desired top/bottom region to choose its action, then operate the corresponding dial. Clicking a region is a simulator shortcut: the model does not turn the real non-touch display into a touchscreen.

## Operate and configure a dial

1. In **Build**, select the dial or relevant feedback region.
2. Choose a compatible **Encoder** action. Check the action assignment rather than assuming a sample such as CPU monitoring is permanent.
3. Switch to **Live Preview** and try rotation/press. Wheel, arrow-key and drag interactions are covered by the community test guide.
4. Check both the dial marker and the assigned action's feedback.

A moving dial marker does not guarantee that an imported plugin is running. Built-in demos simulate values; imported actions require their plugin behaviour or supported simulation to update the screen. If only one demo responds, report the action, dial position and connection state.

## Neo Infobar

Neo has an informational **Neo** controller plus separate navigation Touch Points. Do not treat an Infobar action as a keypad press target. In DeckLab's protocol model, Neo action contexts require the **7.6** version preset.

The SDK layout canvas is **232 × 50**. The supplied artwork guidance also describes a **248 × 58** template with a **232 × 42** safe area. These are different design concepts; keep layout coordinates and artwork-template margins distinct.

For a full-width animation, use artwork prepared for the Infobar, place it directly, and hide its title if you do not want a text overlay.

### Built-in Dino Runner

In version 1.3.11, open **Build → Icon library → Artwork source → Built-in samples**. Choose **Neo Dino Runner** for the selected action, or dock the picker and drag it onto an empty Infobar. DeckLab creates an **Artwork only** action for an empty drop target.

The bundled 232 × 50 GIF stays animated on direct placement and travels with saved profiles. The **+** adds an optional copy to My artwork for favourites. If you use the older 1.3.10 release, update to 1.3.11 or place your own GIF directly.

## Layouts and assets

Open **Layouts & assets** from Build. Check the selected layout source and controller/device suitability before editing. A key image, an Encoder feedback layout and a Neo layout are not interchangeable canvases.

The visible active display area is smaller than the surrounding product bezel. Compare at **Fit** and higher zoom and report overlap/flicker with the scaling details in [Community testing](Community-Testing).

Related: [Artwork and icon library](Artwork-and-Icon-Library) · [Plugins and live testing](Plugins-and-Live-Testing).
