Run DeckLab locally, then open it in your browser. You do not need a physical Stream Deck to explore the virtual workspace.

## Requirements

- Python **3.10 or newer**.
- A recent **Chrome or Edge** browser for the recommended desktop workflow.
- The extracted DeckLab release folder.

Normal use does **not** require Node.js or npm. Those are only needed for developer tests and the optional live plugin example. Python is available from [python.org](https://www.python.org/downloads/).

## Download

Open [Releases](https://github.com/violet89-stack/DeckLab/releases). The documented public baseline is [1.3.11-alpha.33](https://github.com/violet89-stack/DeckLab/releases/tag/v1.3.11-alpha.33).

Under **Assets**, download `decklab-1.3.11-alpha.33.zip` and extract it into a new folder. Use the named release ZIP rather than mixing files from different versions. Keep the complete folder structure.

## Windows

1. Close any earlier DeckLab companion/PowerShell window.
2. Open the extracted folder in File Explorer. It should contain `decklab_host.py`.
3. Type `powershell` in File Explorer's address bar and press Enter.
4. Run:

```powershell
py -3 decklab_host.py
```

If `py` is unavailable but Python is installed, try:

```powershell
python decklab_host.py
```

5. Open **http://127.0.0.1:8975** if it does not open automatically.
6. Check **Help**. This release should show **1.3.11**.

Leave the terminal open while using DeckLab. It runs the local companion. To stop that copy, focus its terminal and press **Ctrl+C**.

## macOS or Linux

Open a terminal in the extracted folder and run:

```sh
python3 decklab_host.py
```

Use the same local browser address. Windows/Linux automated checks exist; desktop rendering and platform-specific behaviour still benefit from community testing. macOS is not part of the current CI matrix.

## First launch

Open **Project**, choose **Load demo plugin**, then **Build demo profile**. Continue with [Your first project](First-Project).

The browser application and the optional plugin connection are separate. **Companion online** means the local host is available. **Plugin socket offline** is expected until a plugin process connects; it does not prevent ordinary artwork editing or built-in simulations.

## Updating without losing work

1. Export your project and an artwork-library backup. See [Saving and exporting](Saving-and-Exporting).
2. Stop the old companion and any manually started plugin process.
3. Extract the new release into a fresh folder and start it there.
4. Refresh the browser and check the version in **Help**.
5. Reopen your exported project if needed; relink imported plugin files where requested.

Keep the same browser profile and local address/port if you want to retain browser autosave. `localhost` and `127.0.0.1` are different browser storage origins. Exported files are the portable backup.

If an old version keeps appearing, check the old terminal first. [Troubleshooting](Troubleshooting) explains this and other startup issues.
