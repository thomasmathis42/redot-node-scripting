# Versions used

| Component | Version |
| --- | --- |
| [Orchestrator](https://github.com/CraterCrash/godot-orchestrator) | `v2.5.stable`, commit `775cc4549657199b385f0a16e4c5523aba8b5500` |
| [redot-cpp](https://github.com/thomasmathis42/redot-cpp) | `ec9ba8da3870ce786aa9e536f40aa93fbaaae362`, in `extern/godot-cpp` |
| Redot 26.2 | `26.2.stable.official.4f5b14aba` |
| Redot 26.3 | `26.3.stable.official.85e520394` |

One build works with both Redot versions. It uses the 26.2 API files in redot-cpp:

| File | SHA-256 |
| --- | --- |
| `extension_api.json` | `453a0cc128bb58333a001f7f43573a5961d973fb7b151af43139869f22d5915c` |
| `gdextension_interface.h` | `4cd695e86b92e2bf4e60bbe19ce137faf41205da1cf94f29e069afec0f7bf320` |

`extern/godot-engine` is Redot's own source code. It's only there for reference, and you don't need it to build.
