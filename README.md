<p align="center">
  <img src="project/addons/orchestrator/icons/Redot_Node_Scripting_Logo.svg" width="160" alt="Redot Node Scripting logo">
</p>

# Redot Node Scripting

**Make game logic by connecting blocks instead of typing code.**

This is a port of [Orchestrator](https://github.com/CraterCrash/godot-orchestrator) 2.5 by Crater Crash Studios. It
works with Redot 26.2 and 26.3, and keeps the original's file types and node names.

The current version is `v2.5.200.stable`. This is the first version for Redot, so try it on a copy of your project
first.

## Features

- **Visual graphs:** build functions, events, variables, and signals by connecting nodes.
- **Works with your scenes:** attach a graph to any node, the same way you attach a script.
- **Mixes with GDScript:** graphs and GDScript can call each other.
- **Dialogue:** show messages and choices with ready-made nodes.
- **Debugging:** set breakpoints and step through a graph while the game runs.

## Install

You need Redot 26.2 or 26.3 on 64-bit Windows.

1. Close Redot.
2. Get the ZIP from the [Releases page](https://github.com/thomasmathis42/redot-node-scripting/releases).
3. Extract it into your project's folder, so you end up with `addons/orchestrator`.
4. Open the project, let it finish importing, then restart the editor.

A **Redot Node Scripting** tab should appear at the top of the editor. The addon won't be in the **Plugins** list,
because Redot loads it automatically.

The Windows ZIP can only export games for Windows. For other systems, you need to
[build it yourself](https://github.com/thomasmathis42/redot-node-scripting/blob/redot-26.2/docs/BUILDING.md).

Don't use the files from the Godot version of Orchestrator. They need Godot 4.7.

## Make your first graph

1. Select a node in your scene and choose **Attach Script**.
2. Set **Language** to **OScript**, then create the script. It's saved as a `.torch` file.
3. In the graph, right-click an empty spot to add a node.
4. Drag from one node's pin to another to connect them, then save and run the scene.

The [Orchestrator documentation](https://docs.cratercrash.space/orchestrator/getting-started/introduction/) explains
every node. It's written for Godot, but the nodes work the same way.

To see a finished example, clone this repository, add the addon's files to it, and open the `project` folder.

## Updates

When the editor starts, the addon asks GitHub whether there's a new version. For now, updates aren't automatic, so
get new versions from the Releases page.

## What's tested

On Windows, all 51 test graphs run correctly in Redot 26.2 and 26.3. They cover functions, variables, signals,
waiting, arrays, dictionaries, and saving and loading. Graphs also work in an exported Windows game.

Not tested yet:

- Building graphs by hand in the editor, including the debugger
- Full games
- Linux, macOS, Android, iOS, and web builds of this version

The official Redot 26.3 editor can crash or report errors as it closes. This also happens without the addon.

## Not included

- Editing Redot 26.3's new `Struct` type in a graph
- Orchestrator features added after 2.5

## Credits and licenses

Orchestrator was created by [Crater Crash Studios](https://github.com/CraterCrash) and
[contributors](https://github.com/thomasmathis42/redot-node-scripting/blob/redot-26.2/AUTHORS.md). This port isn't affiliated with or endorsed by them or Redot Engine.

It uses the [Apache 2.0 license](https://github.com/thomasmathis42/redot-node-scripting/blob/redot-26.2/LICENSE), the same as Orchestrator. The logo is new for this port.
[MODIFICATIONS.md](https://github.com/thomasmathis42/redot-node-scripting/blob/redot-26.2/MODIFICATIONS.md) lists what changed, and
[ASSET_LICENSES.md](https://github.com/thomasmathis42/redot-node-scripting/blob/redot-26.2/ASSET_LICENSES.md) covers the artwork.
