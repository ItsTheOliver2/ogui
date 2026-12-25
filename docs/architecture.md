# OGUI Architecture (Proposal)

This document describes the intended separation of responsibilities. It is a design proposal, not a description of implemented code.

## High-level layers

- **Core:** owns UI contexts, panel lifetimes, tree relationships, invalidation, and event dispatch.
- **Layout:** computes geometry independently from rendering.
- **Input:** translates platform input into focus, pointer, keyboard, and controller events.
- **Widgets:** provides reusable controls built on core panel primitives.
- **Rendering:** exposes drawing abstractions and backend integration points.
- **Themes:** supplies style tokens, typography, colors, and asset references.
- **Compatibility:** adapts existing VGUI-facing game code where feasible without making VGUI assumptions part of the new core.
- **Tools:** supports inspection, diagnostics, and future authoring workflows.

## Design constraints

1. Keep the core independent of a specific game.
2. Avoid global state where an explicit context or service can be used.
3. Keep layout and input behavior testable without a graphics backend.
4. Treat rendering as a replaceable backend.
5. Make game-specific integration an adapter, not a dependency of the core.
6. Document public interfaces and compatibility guarantees.

## Portal 2 as a reference

Portal 2's menu experience is a design reference for navigation, hierarchy, transitions, and presentation. The implementation should be independently authored unless specific source material is separately verified as licensed or explicitly authorized for use.

## Future compatibility strategy

A VGUI compatibility layer may provide adapters for selected interfaces and common panel patterns. Compatibility should be incremental and explicitly documented; OGUI should not promise drop-in compatibility until that behavior is implemented and tested.
