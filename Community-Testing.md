Help turn the alpha into a dependable tool by reporting specific, repeatable results. Artists, profile builders, plugin developers and hardware owners can all contribute.

## A useful first 15 minutes

1. **Startup:** extract a clean release, stop the old companion and confirm the version in Help.
2. **Keys:** edit artwork/title, clear the title, toggle Show title and compare device colours.
3. **Layers:** place an icon over a colour template, remove each layer separately, then Undo and save/reopen.
4. **Rendering:** test Fit and higher zoom with Original, Backlit effect and Light off. Look for flicker and artwork covering the bezel.
5. **Dials:** on + / + XL, test every dial position, rotate both ways, press/release and replace its action. Include dial 4 explicitly.
6. **LCDs:** inspect full-strip and individual segments. On GALLEON, test both rows, all four independent regions and vertical/horizontal split artwork.
7. **Neo:** test informational layouts/artwork and distinguish Infobar behaviour from navigation Touch Points. In 1.3.11, test the bundled dino: animation, dock-and-drag placement, and save/reopen.
8. **Imports:** try the included profile/icon-pack examples, then a copy of your own readable package.
9. **Navigation:** add pages/folders, try a short Multi Action and switch Build/Live Preview/Reports.
10. **Round trip:** export the project and artwork library, reopen them and compare the result.

## Information to include

```text
DeckLab version:
OS and browser versions:
Device model and colour:
OS display scaling / browser zoom / DeckLab zoom:
Action, sample or plugin version:
Test type: built-in simulation / static inspection / running plugin / real hardware
Steps to reproduce:
Expected result:
Actual result:
Does it happen in a new project?
Screenshot or short video:
```

For real-device comparisons, include Stream Deck software and firmware versions plus the exact capture procedure. A photograph or trace should identify which output is simulated and which came from hardware.

## Submit a report

Open [New issue](https://github.com/violet89-stack/DeckLab/issues/new/choose) and use the bug or hardware-verification template. One clear problem per report makes follow-up easier.

**Create bug report** prepares a ZIP locally. Review the archive before attaching it. Sanitisation cannot guarantee that arbitrary plugin logs contain no secrets or personal information. Do not share proprietary plugin binaries or packages without permission.

Report security problems privately via [Security](https://github.com/violet89-stack/DeckLab/security), rather than in a public issue.

## How evidence is described

| Evidence | What it supports |
| --- | --- |
| Screenshot / UI reproduction | A particular rendering or interaction result |
| Passing automated suite | The cases exercised in that environment/commit |
| Live plugin trace | Observed communication for that plugin/scenario |
| Matching hardware trace | The reviewed captured scenario on that hardware/version |

None of these alone proves universal compatibility. See [Protocol coverage](Protocol-Coverage) for the contract and hardware-comparison rules.
