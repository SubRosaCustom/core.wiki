# Hook API

Plugins should use `plugin:addHook`. The global `hook` functions are useful for the SRCC runtime and code that does not belong to a plugin.

## Add and remove a named hook

```lua
hook.add("Logic", "my_logic", function()
	print("logic tick")
end)

hook.remove("Logic", "my_logic")
```

The name must be unique inside that event.

## Run once

```lua
hook.once("Logic", function()
	print("next logic tick only")
end)
```

The function removes itself after it runs.

## Run an event

```lua
local overridden = hook.run("MyEvent", value)
```

Return `nil` to run later handlers, `hook.continue` to stop them without overriding the native event, or `hook.override` to stop them and report an override:

```lua
plugin:addHook("ExitGameCall", function()
	if menu_is_open then
		menu_is_open = false
		return hook.override
	end

	return nil
end)
```

`hook.run` returns `true` when a handler overrides the event.

## Enable native hook dispatch

```lua
hook.enable("DrawUI")
hook.disable("DrawUI")
```

SRCC enables known native events when a registered hook needs them. Plugins normally do not call these functions.

`hook.clear()` disables every known native event. `hook.resetCache()` rebuilds the active hook list from enabled plugins and global hooks.

## Engine hook list

| Hook | Use |
| --- | --- |
| `ConfigLoaded` | Config loaded or reloaded. Receives `isReload`. |
| `Logic` | Client logic tick. |
| `RenderFrame` | Start of client frame rendering. |
| `PostRenderFrame` | End of client frame rendering. |
| `DrawUI` | Draw screen-space UI. |
| `Draw3D` | Draw world-space debug shapes and textures. |
| `DrawModels` | Queue or inspect model drawing. |
| `DrawHuman` | Draw work for one human. Receives `human`. |
| `DrawHumanLabels` | Draw one player label. Receives player and screen values. |
| `DrawMap` | Draw after the map image; project coordinates explicitly. |
| `DrawMapMarkers` | Draw map and minimap markers. |
| `DrawWorldLabels` | Draw world labels after native player labels. |
| `DrawMapMenu` | Draw after the SRC game-info layer, including rosters and map backgrounds. Skipped when the native game-info draw is restored. |
| `DrawMenuItems` | Add native menu items. |
| `PostDrawMenuItems` | Draw after stock menu items. |
| `DrawPlayerMenus` | Runs before a player menu; native drawing always continues. |
| `PostDrawPlayerMenus` | Runs after a player menu. |
| `PlayerControlHandler` | Runs around local player control. |
| `PostPlayerControlHandler` | Runs after local player control. |
| `WriteClientData` | Runs while the client writes its player input packet. |
| `ExitGameCall` | Runs when the user tries to leave the game. |

Read [`hook_meta.lua`](https://github.com/SubRosaCustom/core/blob/0ad2b8d/.meta/template/hook_meta.lua) for the exact arguments.

## Draw a player label

```lua
plugin:addHook("DrawHumanLabels", function(player, x, y, size)
	renderer:drawText(player.name, x, y, size, 1, 1, 1, 1, 0)
end)
```

## Draw a map marker

```lua
plugin:addHook("DrawMapMarkers", function(origin_x, origin_y, scale)
	renderer:drawMapCircle(0, 0, 4, 1, 0, 0, 1, 0)
end)
```

For normal markers, the `blips` API is easier and works on both the map and minimap.
