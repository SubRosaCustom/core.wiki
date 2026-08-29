# Plugins and modes

Plugins and modes use the same base object. A plugin can run with other plugins. Only the selected mode runs.

## File layout

A plugin can be one file:

```text
plugins/shop.lua
```

It can also be a directory:

```text
plugins/shop/init.lua
plugins/shop/menu.lua
plugins/shop/data.lua
```

Modes use the same layout under `modes`.

## Small plugin example

```lua
---@type Plugin
local plugin = ...

plugin.name = "Clock"
plugin.author = "Your name"
plugin.description = "Draws the server clock."

plugin.defaultConfig = {
	x = 20,
	y = 20,
}

plugin:addHook("DrawUI", function()
	renderer:drawText(
		os.date("%H:%M"),
		plugin.config.x,
		plugin.config.y,
		16,
		1,
		1,
		1,
		1,
		0
	)
end)
```

SRCC passes the plugin object as `...` when it loads the file.

## Start and stop work

Use enable and disable handlers for resources that must be created and removed.

```lua
plugin:addEnableHandler(function(is_reload)
	input:bind("shop_open", 24, open_shop, true, 5)
end)

plugin:addDisableHandler(function(is_reload)
	input:removeBind("shop_open")
end)
```

The handlers receive `true` during a reload.

Do not leave input bindings, particles, or other owned state active after the plugin stops.

## Directory modules

A directory plugin can load another file with `plugin:require`:

```lua
local menu = plugin:require("menu")
```

For `plugins/shop/init.lua`, this loads `plugins/shop/menu.lua`. SRCC caches the returned values until the plugin reloads.

## Modes

A mode is enabled when its file name matches `hook.persistentMode`.

Use `config.yml` to set `defaultGameMode` when the server does not set a persistent mode. Do not use a client mode to control authoritative server rules. The client mode should display and handle the client part of the server mode.

## Reloading

Use `/srcreloadplugin shop` after you change `plugins/shop.lua` or a file under `plugins/shop`.

The reload calls disable handlers, clears the old hook and module state, loads the files again, then calls enable handlers. Files can still keep state in globals, so avoid global plugin state unless you want it to survive reloads.
