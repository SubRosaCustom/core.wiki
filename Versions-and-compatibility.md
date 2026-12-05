# Versions and compatibility

These guides were checked on November 16, 2026 against [`core` at `0ad2b8d`](https://github.com/SubRosaCustom/core/tree/0ad2b8d) and the matching client source. A source revision identifies the implementation checked here; it does not prove which binaries a server or player runs.

## Transport

Current source uses control protocol 11, which does not accept older clients; protocol 10 added batched reliable UDP sends and latest-state events. Use matching client and `rs_integration` versions; the handshake rejects mismatches. Deploy and roll back the client and `rs_integration` together. Core supplies the Lua event API, while the native client and integration implement transport.

## Added in 1.1.0

- Game-mode bindings for round state, camera presets, rosters, map and mission data, player menus, buildings, and corporations.
- `DrawWorldLabels`, `renderer:drawMapCircleOutline`, `client.invertMouse`, and `Human.team`.
- An internal event-name hash cache. Event names and their hashes stay the same.

## Latest-state events

```lua
-- Core, client to server:
emitServerEventLatest("preview.position", x, y, z)

-- rs_integration, server to client:
src.emitClientEventLatest(player, "preview.position", x, y, z)
```

The existing event handlers receive latest-state values. Each peer allows 32 distinct latest-state names per session and an encoded argument block of at most 485 bytes. A newer unsent value replaces the queued value for the same name. There are no receipts, processing results, or retries; the final update can be lost. Keep purchases, permissions, lifecycle actions, and other required actions on ordinary reliable events.

## Added in 0.9.9

- `decals` library and `Decal` handle: see [Drawing and models](Drawing-and-models).
- `Texture.color(r, g, b, a)` recolors a texture and keeps its alpha; it replaces the earlier color mask.
- `Texture.loadSpritesheet` and `TextureAnimation`: see [Math, physics, and textures](Math-physics-and-textures).
- `client.mouseWheelDelta`: see [Input and blips](Input-and-blips).
- `hooks.DrawMap` draws on the map and minimap.
- `os.clock`, `os.time`, `os.date`, `string.pack`, `string.unpack`, `string.packsize`, `math.type`, `math.tointeger` and `math.ult`: see [Lua environment](Lua-environment).
- Event values that are truncated or malformed are rejected.
- A server can disable tire marks for connected clients with `config.src.disableClientTiremarks` in `rs_integration`. Older clients ignore the field and cannot enforce it.
