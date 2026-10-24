# Lua environment

SRC hosts core inside a restricted client Lua runtime. The checked native source uses LuaJIT with selected libraries and compatibility helpers; do not assume an unrestricted desktop Lua installation or every Lua 5.3/5.4 API.

`package`, `io`, `debug`, `ffi`, and `jit` are unavailable. `os` exposes only `clock`, `time`, and `date`. Dynamic `load`/`loadstring`, environment mutation helpers, `collectgarbage`, and `string.dump` are unavailable in the checked client source.

`require`, `loadfile`, and `dofile` resolve through the synced script set rather than arbitrary disk files. Script paths are relative to `scripts`; `require` maps dotted module names to directories and caches results. Use `plugin:require` for directory-plugin modules that need the plugin reload lifecycle.

Keep textures, models, and sounds in selected asset owners and load them through their public resource APIs. Use `loadConfig` for synced YAML. The native client supplies compatibility helpers used by core examples, including binary packing; confirm the installed client's API rather than inferring support from a desktop interpreter.

This description checks local native client revision `3fe7bf6` and published core metadata. It does not establish the contents of a released client binary. See [Versions and compatibility](Versions-and-compatibility).
