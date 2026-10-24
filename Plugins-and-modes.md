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
plugin.description = "Draws the local client clock."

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

SRCC passes the plugin object as `...` when it loads the file. `os.date` uses the client machine clock and timezone here; this is not a synchronized server clock.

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

## Scope and runtime rebuilds

Mode and plugin stems use ASCII letters, digits, `_`, and `-`. Disabled plugins and inactive modes do not evaluate their entry files. Put their assets under the corresponding selected owner; see the integration [scoped asset guide](https://github.com/SubRosaCustom/rs_integration/wiki/Scoped-assets).

A plugin patch retains the Lua runtime and unrelated plugin state. A full runtime rebuild starts a new Lua state. `/srcreloadplugin` can become a full replay when assets, selected owners, mode, or level change; do not assume every reload preserves globals.

During disable, remove input binds and blips, stop owned sound emitters, and remove references to owned resources. Core tracks event registrations made during entry evaluation and enable handlers; disabled owners do not receive those events. Registrations from later unrelated callbacks are not automatically assigned that ownership. A patch does not automatically reset every native resource pool. Full native runtime teardown clears Lua-owned state according to the installed client's lifecycle, so reacquire resources after a rebuild.
