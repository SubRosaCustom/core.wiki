# Lua environment

SRC hosts core inside a restricted client Lua runtime. The client uses LuaJIT 2.1 (the luajit2 fork) with selected libraries and compatibility helpers; do not assume an unrestricted desktop Lua installation or every Lua 5.3/5.4 API.

`package`, `io`, `debug`, `ffi`, and `jit` are unavailable. `os` exposes only `clock`, `time`, and `date`. Dynamic `load`/`loadstring`, environment mutation helpers, `collectgarbage`, and `string.dump` are unavailable in the checked client source.

LuaJIT has no integer subtype, so the client provides `string.pack`, `string.unpack`, `string.packsize`, `math.type`, `math.tointeger` and `math.ult` natively, following the Lua 5.4 manual. Numbers are doubles: integer arguments must be exact integers inside the int64 range, unpacked integers beyond 2^53 are rounded, and `math.maxinteger` is 2^53.

The Lua allocator is limited to 1 GiB. Spritesheets and images are limited to 4096 pixels per side and 64 MB per file, and all texture animations together share a 256 MB budget.

`require`, `loadfile`, and `dofile` resolve through the synced script set rather than arbitrary disk files. Script paths are relative to `scripts`; `require` maps dotted module names to directories and caches results. Use `plugin:require` for directory-plugin modules that need the plugin reload lifecycle.

Keep textures, models, and sounds in selected asset owners and load them through their public resource APIs. Use `loadConfig` for synced YAML.

This description checks core `0ad2b8d` and the matching client source. It does not establish the contents of a released client binary. See [Versions and compatibility](Versions-and-compatibility).
