# Hooks and events

Hooks run client Lua when SRC reaches a game or runtime event. Named events carry data between client Lua and server Lua.

## Add a hook

Use `plugin:addHook` inside a plugin:

```lua
plugin:addHook("Logic", function()
	-- Runs on client logic ticks while the plugin is enabled.
end)
```

You can set a priority. Lower numbers run first.

```lua
plugin:addHook("DrawUI", draw_menu, {
	priority = 10,
})
```

The main engine hooks include:

- `Logic`
- `RenderFrame` and `PostRenderFrame`
- `DrawUI`, `Draw3D`, and `DrawModels`
- `DrawHuman` and `DrawHumanLabels`
- `DrawMap`, `DrawMapMenu`, and `DrawMapMarkers`
- `DrawWorldLabels` after native player labels
- `PlayerControlHandler` and `PostPlayerControlHandler`
- `WriteClientData`
- `ExitGameCall`

Read [`hook_meta.lua`](https://github.com/SubRosaCustom/core/blob/0ad2b8d/.meta/template/hook_meta.lua) for the current arguments and return types.

## Add a one-time hook

Code outside a plugin can use:

```lua
hook.once("Logic", function()
	print("next logic tick")
end)
```

Plugins should use `plugin:addHook` so SRCC can remove the hook when the plugin stops.

## Send an event to the server

```lua
emitServerEvent("shop.buy", item_type_index)
```

On the server:

```lua
src.onClientEvent("shop.buy", function(connection, item_type_index)
	local player = src.getClientPlayer(connection)
	if not player then
		return
	end

	-- Check money, distance, and item rules here.
end)
```

The client can ask. The server decides.

## Receive an event from the server

```lua
onServerEvent("shop.open", function(shop_id, shop_name)
	open_shop_menu(shop_id, shop_name)
end)
```

On the server:

```lua
src.emitClientEvent(player, "shop.open", shop_id, shop_name)
```

Register plugin event handlers while the plugin file loads or inside its enable handler. SRCC removes handlers owned by a disabled plugin.

## Event values

Named events support `nil`, booleans, numbers, strings, and binary values made with `blob(bytes)` or `src.blob(bytes)`.

Named events do not encode Lua tables or game userdata. Encode structured data yourself or send separate supported values.

Keep events small. Send large files through the normal SRC file synchronization system.

## Hook return values

Return `nil` to allow later handlers to run. `hook.continue` stops later handlers and reports no override; `hook.override` stops them and reports an override. A native hook may ignore override results, so check its metadata before using a return value to block game behavior.
