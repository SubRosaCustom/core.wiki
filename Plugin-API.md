# Plugin API

Every plugin entry file receives one `Plugin` value through `...`.

```lua
---@type Plugin
local plugin = ...

plugin.name = "Example"
plugin.author = "Your name"
plugin.description = "Shows how the plugin API works."
```

## Plugin fields

Set these fields before the entry file ends:

| Field | Use |
| --- | --- |
| `name` | Display name. |
| `author` | Author name. |
| `description` | Short description. |
| `defaultConfig` | Default settings copied into `plugin.config`. |
| `doAutoReload` | Unused field in the checked published core; setting it does not enable automatic reload. |

SRCC fills these fields:

| Field | Use |
| --- | --- |
| `config` | Merged default and `config.yml` settings. |
| `isEnabled` | Current enabled state. |
| `fileName` | Plugin file or directory name. |
| `fullFileName` | Full single-file name when one exists. |
| `nameSpace` | `plugins` or `modes`. |
| `entryPath` | Synced entry file path. |

## Add a hook

```lua
plugin:addHook("Logic", function()
	-- Plugin logic.
end)
```

Use a priority when order matters. Lower values run first:

```lua
plugin:addHook("DrawUI", draw_ui, {
	priority = 20,
})
```

## Add enable work

```lua
plugin:addEnableHandler(function(is_reload)
	input:bind("example_toggle", 63, on_toggle, true, 20)
end)
```

SRCC calls enable handlers after it loads config, during activation. It sets `plugin.isEnabled = true` and activates hooks only after the handlers succeed. `is_reload` is `true` during a plugin reload. A failed handler leaves the plugin disabled and triggers cleanup.

## Add cleanup work

```lua
plugin:addDisableHandler(function(is_reload)
	input:removeBind("example_toggle")
	blips:remove("example_marker")
end)
```

Remove everything the plugin owns. A reload calls the disable handlers before it loads the new file.

## Load a plugin module

Directory layout:

```text
plugins/example/init.lua
plugins/example/menu.lua
```

Load `menu.lua` from `init.lua`:

```lua
local menu = plugin:require("menu")
menu.open()
```

SRCC caches the returned values. The cache clears when the plugin reloads.

## Print messages

```lua
plugin:print("Loaded", plugin.fileName)
plugin:warn("Missing optional texture")
```

Both functions add the plugin name to the console message. `warn` uses the warning color.

## Enable and disable

```lua
plugin:disable(false)
plugin:enable(false)
```

The argument controls whether SRCC updates its disabled state. Normal client plugins should not save this state directly because the server owns `disabledPlugins.json`.

Use the server commands for persistent changes:

```text
/srcdisableplugin example
/srcenableplugin example
```

## Read config

```lua
plugin.defaultConfig = {
	color = "blue",
	max_rows = 8,
}

plugin:addEnableHandler(function()
	print(plugin.config.color)
	print(plugin.config.max_rows)
end)
```

The matching YAML is:

```yaml
plugins:
  example:
    color: red
    max_rows: 12
```

## Find another plugin

```lua
local other = hook.getPluginByName("other_plugin", "plugins")
if other and other.isEnabled then
	print("Other Plugin is enabled")
end
```

`hook.getPluginByName` checks `plugin.fileName` case-insensitively and accepts an optional namespace. It does not search `plugin.name`. For `plugins/other_plugin.lua`, use `"other_plugin"`.

Use autocomplete for command or console helpers:

```lua
local completion, matched_plugin = hook.autoCompletePlugin("exa", "plugins")
```

## Find new files

```lua
local loaded_count = discoverNewPlugins()
print(loaded_count)
```

This scans `plugins` and `modes` for entries that were not present at startup. Normal SRC refresh and patch handling already calls this when required.

## Method list

| Method | Use |
| --- | --- |
| `plugin:enable()` | Run enable handlers and activate plugin hooks. |
| `plugin:disable()` | Deactivate hooks and run disable handlers. |
| `plugin:print()` | Print a scoped normal message. |
| `plugin:warn()` | Print a scoped warning. |
| `plugin:require()` | Load and cache a directory plugin module. |
| `plugin:addHook()` | Add a plugin-owned hook. |
| `plugin:addEnableHandler()` | Add startup or reload work. |
| `plugin:addDisableHandler()` | Add cleanup work. |
| `plugin:reload()` | Disable, clear, reload, and enable the plugin. |

`callEnableHandlers`, `callDisableHandlers`, `setConfig`, `load`, `_activate`, and `_deactivate` are runtime methods. Plugin code should use the public methods above.
