Use an exported file for a portable backup. Browser autosave is convenient but belongs to one browser profile and local address/port.

## Choose the right export

| Export | What it preserves | How to create it |
| --- | --- | --- |
| `.decklab-project.json` | Project notes, profile data, plugin manifest snapshot and QA history | **Project → Save project file**, or **Reports → Save project** |
| `.decklab-profile.json` | DeckLab profile structure, supported settings and placed artwork | **Build → Session → Export** |
| `decklab-artwork.json` | Artwork-library assets and metadata | **My artwork → Export** |
| PNG asset | Static artwork produced by the asset creator | **Create / edit asset** workflow |
| Layout JSON | Authored layout data | **Layouts & assets → Export layout** |
| Compatibility JSON | Structural device-fit findings | **Compare devices → Export report** |
| QA / comparison / coverage / trace files | The selected test results or session data | Relevant **Test** or **Reports** export control |
| Plugin catalogue JSON | Remembered catalogue metadata | **Plugins → Export index** |
| Bug-report ZIP | Diagnostic snapshot prepared locally | **Create bug report**; review before sharing |

## Save and reopen a project

1. Name the project and add useful notes in **Project**.
2. Choose **Save project file** and keep the downloaded JSON somewhere you can find it.
3. Use **Open project** to restore that file in DeckLab.
4. Relink or rescan imported plugin files if requested.
5. Check pages, placements and artwork after reopening.

The plugin snapshot contains manifest information, **not imported plugin executable files**. It is not a self-contained runnable plugin bundle. An artwork-library backup is also separate from the project's placed artwork.

Directly placed GIF artwork is preserved in supported profile exports. Artwork converted through the static asset creator is a PNG result. Resource-map entries do not imply that all referenced local files have been embedded.

## What is not exported yet

DeckLab does not currently build installable `.streamDeckPlugin` packages or native `.streamDeckProfile` packages. Importing a readable native package and exporting a DeckLab JSON file are different workflows.

Do not rename a DeckLab JSON export to a native Stream Deck extension. Native package export and assisted migration remain possible future work, not current capabilities.

## Autosave and browser storage

Use the same browser profile and `http://127.0.0.1:8975` origin to return to the same local workspace. Another browser, private browsing, a different port or `localhost` instead of `127.0.0.1` can show separate storage.

Before clearing browser data, updating DeckLab or experimenting with imports, export both your project/profile and your artwork library. **Restore autosave** is a local recovery aid, not an external backup.

Related: [Troubleshooting](Troubleshooting) · [Privacy and security](Privacy-and-Security).
