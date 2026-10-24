# Lua API

SRCC combines two Lua API layers:

1. Native functions and types exposed by the SRC client.
2. High-level helpers added by SRCC.

API definitions for the checked published revision are kept in these files; consult [Versions and compatibility](Versions-and-compatibility) before using newer main-branch metadata:

- [`globals.lua`](https://github.com/SubRosaCustom/core/blob/47dda126fed8509bb3bd67cca68f8d9d3b22de82/.meta/template/globals.lua)
- [`types.lua`](https://github.com/SubRosaCustom/core/blob/47dda126fed8509bb3bd67cca68f8d9d3b22de82/.meta/template/types.lua)
- [`hook_meta.lua`](https://github.com/SubRosaCustom/core/blob/47dda126fed8509bb3bd67cca68f8d9d3b22de82/.meta/template/hook_meta.lua)

Use those files with Lua Language Server. They contain the current parameters, return types, fields, and read-only rules.

## Common globals

`client` contains local player, human, camera, and game state.

`renderer` draws text, rectangles, textures, models, and other client graphics.

`players`, `humans`, `items`, `vehicles`, and `trafficCars` let client Lua read current game objects.

`itemTypes` and `vehicleTypes` contain stock types and types sent by the server.

`physics` provides level, human, and vehicle intersection checks.

`Texture` loads and owns client textures.

`particle` creates named particle emitters.

## SRCC helpers

`hook` registers and runs client hooks.

`input` owns named key bindings.

`blips` owns map marker data.

`loadConfig()` reads `config.yml` or another synced YAML file.

`discoverNewPlugins()` finds plugin and mode files added after startup.

`onServerEvent(name, function)` registers a server-to-client event handler.

`emitServerEvent(name, ...)` sends an event to server Lua.

`blob(bytes)` wraps raw bytes for a named event.

## Internal functions

Names that start with `__src_` connect SRCC to the native client runtime. Plugins should not call them.

Examples include:

```text
__src_dispatch_hook
__src_dispatch_keybind
__src_emit_server_event
__src_apply_plugin_patch
__src_list_scripts
__src_read_file
```

They can change when the client runtime contract changes. Use the public SRCC functions instead.

## Read-only values

Some native fields are read-only because the game owns them. Lua Language Server shows this in the metadata. Do not use `pcall` to hide an invalid write. Check the API definition and use the function that owns the change.

## API guides

- [Plugin API](Plugin-API)
- [Type reference](Type-reference)
- [Hook API](Hook-API)
- [Input and blips](Input-and-blips)
- [Drawing and models](Drawing-and-models)
- [Sounds and particles](Sounds-and-particles)
- [Game objects](Game-objects)
- [Math, physics, and textures](Math-physics-and-textures)
- [Events and binary data](Events-and-binary-data)

See [Lua environment](Lua-environment) for sandbox limits, [Versions and compatibility](Versions-and-compatibility) for the published baseline, and [Plugins and modes](Plugins-and-modes) for resource and reload ownership.
