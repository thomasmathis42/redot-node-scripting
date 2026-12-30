# Build from source

## What you need

- Git and Python 3
- CMake 3.23 or newer, and Ninja
- A C++20 compiler. On Windows, use an x64 Visual Studio developer prompt.

## Get the source

```shell
git clone https://github.com/thomasmathis42/redot-node-scripting.git
cd redot-node-scripting
git submodule update --init extern/godot-cpp
```

## Build

```shell
cmake --preset windows-editor
cmake --build build/windows-editor
cmake --preset windows-release
cmake --build build/windows-release
```

The first build is for the editor, and the second is for exported games. Both are saved in
`project/addons/orchestrator`. There are similar presets for Linux, macOS, Android, iOS, and the web in
`CMakePresets.json`.

## Test

Set `REDOT_BIN` to the Redot console editor:

```shell
python tests/run_integration_tests.py --redot-binary "$REDOT_BIN"
python -m unittest discover -s tests -p "test_*.py"
```

The official Redot 26.3 editor can crash or report errors as it closes, even without this addon, so the first command
can fail while it imports the project. To run the tests anyway, import `tests` with Redot 26.2, then add
`--skip-import`.

To also test the updater's safety checks, add `-DREDOT_NODE_SCRIPTING_BUILD_TESTS=ON` to the first `cmake` command.

## Make the ZIP

Copy these files into `project/addons/orchestrator`:

- `ASSET_LICENSES.md`, `AUTHORS.md`, `CHANGELOG.md`, `LICENSE`, `MODIFICATIONS.md`, and `README.md`
- `extern/godot-cpp/LICENSE.md`, saved as `THIRD_PARTY_LICENSES/redot-cpp-LICENSE.md`

Then run:

```shell
python tools/package_release.py project dist/redot-node-scripting-v2.5.200.stable-windows.zip --version v2.5.200.stable --redot-compatibility v26.2.0 --redot-compatibility-maximum v26.3.0 --platform windows
```

Delete any `.lib` and `.exp` files from the addon folder first. Leave out `--platform` for a ZIP with every system,
named `redot-node-scripting-v2.5.200.stable-plugin.zip`. That kind also needs `--manifest release_manifests.json`,
which the built-in updater reads.
