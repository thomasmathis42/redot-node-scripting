# Changes from Orchestrator

Redot Node Scripting is based on Orchestrator 2.5, commit `775cc4549657199b385f0a16e4c5523aba8b5500`, from
<https://github.com/CraterCrash/godot-orchestrator>.

Orchestrator is copyright 2023-present Crater Crash Studios LLC and its contributors, under the Apache 2.0 license.
The changes and new artwork are copyright 2026 Thomas Mathis, under the same license.

## What changed

- **Redot support.** The code works with Redot 26.2 and 26.3 instead of Godot 4.7.
- **New name and logo.** Orchestrator's logos aren't covered by its code license, so they were replaced.
- **Safer updates.** The built-in updater only accepts files from this project. It checks their name, size, and
  checksum, and restores the old version if an update fails.
- **Saving fixed.** Saving a graph could crash the editor because of how some lists were created.
- **Deep recursion fixed on Windows.** A function that calls itself more than 112 levels deep now stops with an error
  instead of crashing the game.
- **Redot 26.3's `Struct` type is handled safely** when it passes through a graph.

## What stayed the same

These names are unchanged, so projects made with Orchestrator still open:

- The `addons/orchestrator` folder
- The `.os` and `.torch` file types
- The `OScript` classes
- The `orchestrator/` project settings

## Trademarks

This is an unofficial project. It isn't affiliated with, sponsored by, or endorsed by the Redot Engine project or
Crater Crash Studios LLC. It doesn't include either one's logo. The Apache 2.0 license doesn't grant rights to use
their names or logos.
