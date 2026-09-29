DeckLab is designed to run locally. Its security and privacy boundaries differ between artwork editing, package inspection and running third-party code.

## Local data

DeckLab has no built-in analytics or telemetry uploader. Project/profile autosave, artwork-library data and preferences stay in the browser profile unless you export them.

Catalogue discovery may request public data through the companion. Opening Marketplace/documentation links contacts those websites. Imported PI web content and manually launched plugins can have their own network behaviour.

## Local companion

The companion binds to `127.0.0.1`, validates expected Host/Origin values and rejects unrelated cross-site browser requests. It is intended for a trusted local computer, not a publicly exposed service.

This is not authentication against other native programs already running on that computer. Do not expose the companion through a public tunnel or port-forwarding setup.

## Imported code

- Static package inspection does not execute imported plugin application code.
- Property Inspector previews load third-party web content through the existing sandboxed bridge; this is not a general sandbox for arbitrary hostile content.
- DeckLab does not automatically launch imported native programs.
- A manually launched plugin runs as a normal process with its own permissions and network/filesystem behaviour.

## Diagnostic exports

**Create bug report** creates a ZIP locally and does not upload it automatically. It can include build/platform/display information, a sanitised project/profile snapshot, reports and traces.

The exporter is designed to omit notes, executable files, common secret fields and common home-directory prefixes. Arbitrary logs can still contain private information. Review the archive before sharing it. Ordinary project exports are not the same thing as sanitised bug reports and can include your project notes.

## Report a security problem

Open the repository [Security tab](https://github.com/violet89-stack/DeckLab/security) and choose **Report a vulnerability**. Private vulnerability reporting is enabled. Do not place credentials, exploit details or proprietary plugin code in a public issue.

For the detailed policies, read [PRIVACY.md](https://github.com/violet89-stack/DeckLab/blob/main/PRIVACY.md) and [SECURITY.md](https://github.com/violet89-stack/DeckLab/blob/main/SECURITY.md). Targeted security regression checks are not a penetration-test certification.
