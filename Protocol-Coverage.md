DeckLab tracks documented SDK behaviour using a canonical contract, packet fixtures and regression results. The goal is an evidence-based view of what is implemented, partial, missing or outside scope.

## Four directions

| Channel | Examples |
| --- | --- |
| Host → plugin | Action lifecycle, key/dial events and settings responses |
| Plugin → host | Registration, image/title/feedback updates and settings requests |
| Host → Property Inspector | PI settings and communication responses |
| Property Inspector → host | Registration, settings writes and messages to the plugin |

Support in one direction does not imply support in the other. Controller-specific payloads and version boundaries also matter.

## Use the report

Open **Reports → SDK protocol coverage**. Choose the comparison version, run the regression suite and inspect individual entries. Export coverage or a session trace when investigating an issue. The isolated fixture run does not change the current profile.

The contract supports **Full**, **Partial**, **Implemented—needs hardware**, **Not implemented**, **Not applicable** and **Outside scope** statuses. A passing rejection test is useful evidence of a guard; it does not earn implemented-behaviour coverage for the rejected API.

## Public baseline

The 1.3.11 source documents **55 directional entries** and **256 packet fixtures**. At the 7.6 snapshot, 54 entries are applicable because historical `dialPress` is excluded. Core behaviour fixtures cover 33 of those 54 entries; this is **not a 61% full-compatibility claim**.

No entry is claimed completely covered, and no API is declared physically hardware-validated. Fixtures are synthetic test evidence. Some response behaviours are exercised through command fixtures without receiving separate response-row credit.

## Version-aware behaviour

DeckLab provides presets for **6.0, 6.1, 6.4, 6.5, 6.7, 7.0, 7.1 and 7.6**. These represent targeted documented protocol differences, not every historical software behaviour.

| Preset boundary | Behaviour modelled by DeckLab |
| --- | --- |
| 6.0 | Historical `dialPress` with pressed true/false |
| 6.1–6.4 | `dialDown`/`dialUp` plus deprecated `dialPress` |
| 6.5+ | `dialDown`/`dialUp` without `dialPress`; deep-link gate and Multi Action lifecycle controller information |
| 6.7+ | PI `isInMultiAction` field |
| 7.0+ | `deviceDidChange` gate |
| 7.1+ | Resource behaviour gate |
| 7.6 | Neo action contexts |

Restart an already running plugin after changing the version so that its launch/registration information agrees with the selected preset.

## Important remaining gaps

- `switchToProfile` is explicitly unsupported.
- Visual rendering, nested layout schemas and error cases are not exhaustive.
- Older Inspect/live QA dispatchers are partly separate from the core engine.
- Application/system/deep-link events can be injected; DeckLab does not monitor OS applications or install an OS deep-link handler.
- PI simulation does not recreate every official-host behaviour.
- Physical timing, firmware behaviour and visual equivalence remain unverified.

Protected/undocumented Marketplace internals are outside the documented SDK denominator.

## Hardware trace comparison

Reports can compare a DeckLab trace with a genuine hardware capture. Match device, version, profile, actions, settings and reproduction steps. Capture original packets in all relevant directions, before an SDK wrapper transforms them.

The comparator preserves order and payloads while consistently normalising selected top-level identifiers. It does not validate timing or visual output. A reviewed match supports **that scenario**, not automatic API-wide hardware coverage.

Use the repository's [capture format and procedure](https://github.com/violet89-stack/DeckLab/blob/v1.3.11-alpha.33/HARDWARE-VALIDATION.md). Remove secrets consistently before sharing traces.

## Sources and developer entry points

- [Canonical contract](https://github.com/violet89-stack/DeckLab/blob/v1.3.11-alpha.33/sdk-contract.json)
- [Detailed implementation notes](https://github.com/violet89-stack/DeckLab/blob/v1.3.11-alpha.33/PROTOCOL-COVERAGE.md)
- [Official plugin WebSocket reference](https://docs.elgato.com/streamdeck/sdk/references/websocket/plugin/)
- [Official Property Inspector reference](https://docs.elgato.com/streamdeck/sdk/references/websocket/ui/)
- [Official WebSocket changelog](https://docs.elgato.com/streamdeck/sdk/references/websocket/changelog/)
- [Official Neo Infobar guide](https://docs.elgato.com/streamdeck/sdk/guides/neo-infobar)

See [Contributing and roadmap](Contributing-and-Roadmap) for local checks. Session traces may include simulated/offline emissions; they do not prove delivery to a connected plugin or real device.
