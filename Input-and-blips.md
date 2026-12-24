# Input and blips

## Cursor for a custom menu

Set `client.enableMouse = true` when opening a custom menu, then set it to `false` when closing it. Use `client.mouse` for the cursor and button state. Reset your menu state on plugin disable. The client clears `enableMouse` when it rebuilds Lua.

`client.isTabMenu` controls the native Tab player list. Use `enableMouse` when your own UI just needs a cursor.

## Bind a toggle key

A toggle callback runs on press and release:

```lua
plugin:addEnableHandler(function()
	input:bind("menu_key", 63, function(player, pressed)
		if pressed then
			menu_open = not menu_open
		end
	end, true, 20)
end)
```

The arguments are the bind name, scancode, callback, toggle mode, and priority. Toggle mode defaults to `true` and priority to `100`. Lower priorities run first.

The key is an [SDL scancode](https://wiki.libsdl.org/SDL2/SDL_Scancode) (`SDL_SCANCODE_*`), not an SDL keycode. It names a physical key position, so it does not change with the keyboard layout. Pass the number: `63` is F6, `64` is F7, and `24` is U.

## Bind every key state

Pass `false` for toggle mode:

```lua
input:bind("hold_action", 64, function(player, state)
	if state == input.state.begin then
		print("pressed")
	elseif state == input.state.current then
		print("held")
	elseif state == input.state.ended then
		print("released")
	end
end, false, 20)
```

The state values are:

```text
input.state.begin   0
input.state.ended   1
input.state.current 2
```

## Remove a bind

```lua
plugin:addDisableHandler(function()
	input:removeBind("menu_key")
	input:removeBind("hold_action")
end)
```

Bind names are global inside SRCC. Prefix them with your plugin name to avoid a collision. `input:bind` rejects duplicate names; bind during enable and remove the bind during disable. Examples on this page are separate fragments unless they explicitly share state.

## Add a blip

```lua
blips:add("shop", {
	worldX = 120,
	worldZ = -45,
	r = 0.2,
	g = 0.8,
	b = 1.0,
	a = 1.0,
	size = 2.0,
	shape = blips.shape.diamond,
	clamp = true,
})
```

Available shapes are `square`, `rectangle`, `diamond`, `circle`, and `arrow`.

Use `yaw` for an arrow or rectangle:

```lua
blips:add("vehicle", {
	worldX = vehicle.pos.x,
	worldZ = vehicle.pos.z,
	shape = blips.shape.arrow,
	yaw = 1.2,
})
```

Shape rotation follows the map. `yaw` adds an offset in radians.

## Use an icon

```lua
local shop_icon = Texture.loadFromFile("texture/shop.png")

blips:add("shop_icon", {
	worldX = 120,
	worldZ = -45,
	icon = shop_icon,
	size = 3,
	yaw = 1.2,
	rotateWithMap = true,
})
```

Set `rotateWithMap` to `true` when the icon must rotate with the map. `yaw` adds an offset in radians.

## Use text

```lua
blips:add("meeting", {
	worldX = 120,
	worldZ = -45,
	text = "Meet here",
	size = 12,
})
```

Text is drawn when the blip has no valid icon. If neither an icon nor text is available, the selected shape is drawn.

## Update a blip

```lua
blips:update("vehicle", {
	worldX = vehicle.pos.x,
	worldZ = vehicle.pos.z,
})
```

Only supplied fields change.

## Read or remove a blip

```lua
local marker = blips:get("shop")
if marker then
	print(marker.worldX, marker.worldZ)
end

blips:remove("shop")
```

Remove plugin-owned blips, including `shop_icon`, in a disable handler. Blip names are global too, and `blips:add` rejects duplicates. Use `blips:update` to change an existing marker. Place `texture/shop.png` under a selected asset owner before running the icon example.

## Read the mouse wheel

`client.mouseWheelDelta` holds the wheel notches accumulated since it was last reset. Positive values are away from the user. Write 0 after reading it. The value accumulates across Lua runtime resets.

```lua
plugin:addHook("DrawUI", function()
	local notches = client.mouseWheelDelta
	if notches ~= 0 then
		client.mouseWheelDelta = 0
		print("wheel", notches)
	end
end)
```
