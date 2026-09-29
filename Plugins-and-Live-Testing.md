DeckLab separates finding a plugin, inspecting its package and running its code. These steps provide different kinds of evidence.

## Discover and inspect

The **Plugins** workspace offers catalogue links and local package/library inspection. Opening an Elgato Marketplace link does not download an entitlement or make a protected package inspectable.

Use **Scan plugin library folder** with a folder containing `.sdPlugin` directories. Search remembered entries by package/author/action and filter inspection status. Rescan when actual package files are needed: the saved catalogue is metadata, not an installed plugin store.

| Result | Meaning |
| --- | --- |
| Inspectable development package | A readable manifest lets DeckLab inspect declared actions, controllers, assets, layouts and PI references |
| Marketplace-protected package | Protected/binary content was recognised; DeckLab stops gracefully without decrypting it |
| Invalid development package | A readable manifest has a parse or structure problem that should be investigated |

Static inspection does not execute the imported plugin application code and does not prove runtime compatibility. Property Inspector previews are different: they load third-party web content in the existing sandboxed bridge.

## Try the bundled live demo

Use Node.js **22 or newer**. Start the Python companion as described in [Getting started](Getting-Started), and leave it running. Load/build the demo profile in DeckLab.

Open a **second terminal in the DeckLab folder** and run:

```sh
node examples/live-plugin/com.decklab.live.sdPlugin/bin/plugin.js -port 8975 -pluginUUID com.decklab.hostdemo -registerEvent registerPlugin -info "{}"
```

Watch the plugin connection indicator, operate the demo controls, and inspect the resulting events/feedback. Stop the plugin process when finished. This example's arguments apply to the bundled demo; other plugin runtimes and launch requirements can differ.

## Connection states

- **Companion online:** the browser can reach DeckLab's local host/bridge.
- **Plugin socket offline:** no matching live plugin connection has been established. Built-in simulations can still work.
- **Plugin connected:** registration/transport succeeded. Individual APIs, controllers and effects still need checking.

DeckLab does not automatically start or stop imported executables. A manually launched native plugin runs with its own normal process permissions and may access the network or local files. Run code you trust.

## Property Inspectors, settings and layouts

PI communication and selected settings/global-settings/resource/version behaviour use the protocol adapter. This remains partial simulation, not full equivalence to the official host. The manifest/controller type and current version preset matter.

A recognised event name or valid layout file alone does not establish correct rendered output. Use targeted tests and compare real-device captures where available.

## Record a useful result

Note the plugin version, operating system, target device, emulated host version, action and exact steps. State whether the finding came from **static inspection**, a **built-in simulation** or an **actually running plugin**. Export a session trace or QA report, review it, and share only files you have permission to distribute.

Related: [Protocol coverage](Protocol-Coverage) · [Community testing](Community-Testing) · [Privacy and security](Privacy-and-Security).
