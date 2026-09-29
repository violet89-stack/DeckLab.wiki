This short walkthrough uses bundled examples and simulated actions. No third-party plugin or hardware is required.

## 1. Open a demo

In **Project**, choose **Load demo plugin** and **Build demo profile**. Open **Device Studio → Build** and choose a device from the device selector.

For a small first project, use **Stream Deck / MK.2**. Try **Neo** for an Infobar or **Stream Deck +** for dials and a touch strip.

## 2. Select a key

Click an assigned key to open its inspector. You can also drag an action from the left action library onto a compatible empty control. Use **Artwork only** when you want a visual without a simulated command.

The **Action** field controls behaviour. The **Title** controls displayed text. Clear the title or turn off **Show title** for an image-only key. The action's name in the inspector remains useful identification and is not a title you need to erase.

## 3. Add two artwork layers

1. Choose **Background → Colour templates** and select a finish, colour and tone.
2. Choose **Image / icon → Choose image / icon**.
3. Select **Elgato icons**, search for an icon and apply it.

The icon sits in front of the background. Transparent areas reveal the layer beneath. The **×** beside a layer removes only that layer. Try **Undo** and **Redo** after making a change.

Adjust image fit and title placement, then compare **Original**, **Backlit effect** and **Light off** in Display appearance. These are preview effects.

## 4. Try Live Preview

Switch to **Live Preview** to operate the virtual device. For dial experiments, place a compatible Encoder/demo action and rotate or press the dial.

Built-in volume, brightness and monitoring examples use simulated values. A third-party plugin action may need its actual plugin process to be connected before it changes feedback.

## 5. Compare devices

Choose **Compare devices**. Inspect capacity, controller support and placements on another target. This is a structural check; changing the target does not automatically redesign your profile.

## 6. Save a portable copy

Go to **Project → Save project file**. Reopen the exported `.decklab-project.json` to test that your work returns as expected. Imported plugin executable files are not embedded in the project.

Next: [Artwork and icon library](Artwork-and-Icon-Library), [LCDs, dials and Neo](LCDs-Dials-and-Neo), or [Profiles and Multi Actions](Profiles-and-Multi-Actions).
