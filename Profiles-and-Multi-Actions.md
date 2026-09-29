A profile holds the actions placed on a device, their configuration/artwork and their page/folder arrangement.

## Import and explore

Use **Build → Import profile** for a supported DeckLab JSON profile or readable `.streamDeckProfile` package. Start with a copy of your own profile, or try `examples/builtin-actions.streamDeckProfile`.

Open **Explore profile** to inspect pages, folders and assignments. Native imports reconstruct supported structures; unsupported fields, package variants or device behaviour may need manual adjustment. Importing a profile does not install its plugins.

## Pages and folders

Use **Pages & folders** to add or rename a page and navigate back out of a folder. Drag a **Folder** from the System action library when you need nested organisation. Inspect the selected page and breadcrumb before changing placements.

Changing devices preserves assignments. A key outside the target's range may be invisible on that surface rather than deleted. Use **Check device fit / Compare devices** to review these cases.

## Multi Actions

Add **Multi Action** from the System library and use its sequence editor to arrange ordered steps and waits. Move, duplicate or remove steps and adjust their delays.

Test short sequences first so it is clear which step changed the state. A configured step may be a simulation, a supported plugin action or a behaviour that still needs live-plugin validation; adding it to a sequence does not make every external effect available.

**Multi Action Switch** and state artwork are related but separate concepts. State A/B artwork controls appearance; it does not automatically add switching behaviour to an ordinary single-state action.

## Starter examples

Starter pages and the built-in LCD demos provide configurations to learn from. They can add demo content to the current profile, so save your work first when exploring them in an existing project.

Monitoring examples are sample values. Interaction scenarios can simulate inputs and application conditions; they do not monitor your operating system or launch applications as a complete smart-profile service.

## Moving a profile between devices

Use the compatibility inspector to identify missing controllers, overflow and placement differences. Its coordinate preview is read-only and does not automatically reflow the profile. Make a copy and adapt it manually after reviewing the results.

Exporting a DeckLab profile produces `.decklab-profile.json`, not a native `.streamDeckProfile` package. See [Saving and exporting](Saving-and-Exporting).
