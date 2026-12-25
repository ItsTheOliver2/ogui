# OGUI Design Goals

## Product identity

OGUI (Olive GUI) is intended to be a reusable GUI framework for Olive Source and community-developed games.

Its design direction combines:
- The flexibility and extensibility associated with VGUI.
- The clean hierarchy, navigation, and restrained presentation used by Portal 2's menus.
- A distinct Olive identity that can be themed per game.

## Experience goals

- Clear visual hierarchy and readable typography.
- Keyboard, mouse, and controller navigation.
- Predictable focus behavior and accessible interaction states.
- Subtle, purposeful transitions rather than animation for its own sake.
- Theme customization without rewriting widget behavior.
- Game-specific presentation on top of shared framework behavior.

## Engineering goals

- Stable, documented APIs.
- Replaceable rendering backends.
- Testable layout and input systems.
- Incremental VGUI migration support.
- No dependency on proprietary or unauthorized code.
- Community contributions with traceable source and licensing.

## Non-goals for the initial foundation

- Claiming complete VGUI compatibility.
- Claiming that Portal 2's original UI implementation has been ported.
- Shipping a finished renderer or widget toolkit before the architecture is validated.
