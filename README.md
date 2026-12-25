# OGUI — Olive GUI

OGUI (Olive GUI) is an independent, community-extensible GUI framework for Olive Source and other projects in the Source-engine ecosystem.

The project aims to evolve ideas from Valve's VGUI and the Portal 2 menu experience into a maintainable framework with a clear public API, modernized presentation, and compatibility layers for existing game interfaces.

> **Early development:** OGUI is currently a project foundation, not a working VGUI replacement. APIs, architecture, rendering backends, and compatibility guarantees are not yet implemented.

## Project goals

- Provide a reusable GUI foundation for multiple games and community projects.
- Recreate desirable Portal 2 menu interaction and visual-design principles through independently authored implementation.
- Provide a migration and compatibility path for VGUI-based interfaces where practical.
- Keep core UI, rendering, input, widgets, themes, and game integration cleanly separated.
- Welcome community contributions, including widgets, themes, backends, documentation, and game integrations.

## Relationship to Valve code

OGUI may study and build upon code that is publicly available under terms permitting the intended use. Every imported component must have its source, license, copyright notices, and modification history recorded.

The existence of publicly accessible code does not by itself grant permission to copy or redistribute it. No leaked or otherwise unauthorized Portal 2 source code is included in this repository. Any future use of additional Valve code is conditional on a verified license or explicit written authorization covering the intended use and redistribution.

Portal 2 is a design and behavior reference for OGUI, not a claim of affiliation or endorsement by Valve.

## Planned areas

| Area | Responsibility |
| --- | --- |
| Core | Application, context, panel and lifecycle abstractions |
| Rendering | Backend interfaces and drawing primitives |
| Input | Keyboard, mouse, controller and focus navigation |
| Widgets | Buttons, labels, lists, sliders, text entry and more |
| Layout | Containers, sizing, anchoring and responsive layout |
| Themes | Style tokens, skins, fonts and assets |
| Compatibility | VGUI-facing adapters and migration helpers |
| Tools | UI inspection, debugging and authoring support |

See [docs/architecture.md](docs/architecture.md) and [docs/design-goals.md](docs/design-goals.md).

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. Do not submit code or assets unless you have the rights to contribute them under a license compatible with this project.

## Licensing

A repository-wide license has not yet been selected. Until one is added, do not assume that the contents of this repository are licensed for unrestricted reuse. Third-party components retain their own licenses and notices.

## Name

OGUI stands for **Olive GUI**.
