Start with the symptom below. Keep an exported project/artwork backup before clearing browser data or replacing a release folder.

## An older version keeps opening

The old Python companion may still be serving the application. Close its PowerShell/terminal or stop it with **Ctrl+C**, start the companion from the new extracted folder, then refresh the browser. Check **Help** again.

This can look like a rollback even when the new files are correct. Clearing cache is not the first step. If the correct companion is definitely running, try a hard refresh; preserve exports before any browser-storage reset.

## `py` or `python` is not recognised

Install Python 3.10+ from its official source. On Windows try `py -3 --version` or `python --version` to check the command. Open a new terminal after installation. On macOS/Linux use `python3`.

## `decklab_host.py` cannot be found

Open the terminal in the extracted folder containing that file. Do not run from inside the ZIP or from a parent folder. Re-extract the full release if assets or files are missing.

## Address already in use, or the wrong copy appears

Check for another DeckLab terminal using port 8975. Stop the earlier copy intentionally, then start the desired version. Do not terminate unrelated processes indiscriminately.

## The workspace or artwork seems to have disappeared

Check the browser profile, private-browsing mode and address. `localhost`, `127.0.0.1` and different ports have separate browser storage. Return to the original origin or import your saved project/artwork backup.

## Companion online, but plugin socket offline

These indicators describe different connections. The companion serves DeckLab; a live plugin must be started separately and register. Artwork editing and built-in demos do not require a third-party plugin process. See [Plugins and live testing](Plugins-and-Live-Testing).

## A dial rotates, but the LCD value does not change

Check the selected action/controller and whether it has built-in simulation or requires a connected plugin. Select the physical dial to change its assignment. On GALLEON select the relevant top/bottom region first.

If a built-in Encoder demo still does not respond, report the exact action and dial number, including whether the marker moves and whether another sample works. A visible rotation alone is not evidence of plugin feedback.

## An action name or unwanted text covers my icon

Select the key in Build. Clear **Title** or disable **Show title**. The **Action** selector names the behaviour and remains visible in the inspector.

If text remains on the key, check whether it is baked into the image or supplied by a running plugin. If it still appears to be a title-overlay bug, attach the build, action and reproduction steps.

## My background replaces my icon

Use the separate **Background → Colour templates** and **Image / icon** rows. Layering is available in the 1.3.10 release. Confirm Help shows the expected version and remove layers with their individual **×** controls.

## My GIF became a still image

The asset creator exports static PNGs. Reapply the original GIF directly through the artwork picker rather than processing it through Create / edit asset.

## Some keys vanished after switching devices

Assignments outside the new target's range are preserved but may not be visible. Open **Compare devices** and inspect overflow/controller findings, or switch back to the original device. There is no automatic reflow.

## A package is marked protected

That is different from a broken readable manifest. DeckLab does not decrypt Marketplace protection. Use a readable development package you are authorised to inspect.

## Zoom flickers or controls do not align

Capture a screenshot/video at Fit and at the failing zoom. Include device/colour, browser version, browser zoom, operating-system scaling and DeckLab zoom. Windows GPU/display behaviour still needs manual testing. Avoid assuming automated browser checks prove this case.

If none of these resolves it, follow [Community testing](Community-Testing) and submit a reproducible issue.
