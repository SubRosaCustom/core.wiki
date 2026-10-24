# Configuration

SRCC reads `config.yml` from the root of the synced script directory.

```yaml
defaultGameMode: my_mode

plugins:
  noclip:
    toggleScancode: 63
```

## Default mode

`defaultGameMode` selects the first client mode when the server has not already sent a persistent mode.

```yaml
defaultGameMode: showcase
```

The value must match a file or directory name under `modes`:

```text
modes/showcase.lua
```

or:

```text
modes/showcase/init.lua
```

The server-supplied persistent mode takes priority over `defaultGameMode`.

## Plugin settings

Each plugin reads its settings from `config.plugins.<file-name>`.

For `plugins/shop.lua`:

```yaml
plugins:
  shop:
    openScancode: 24
    showPrices: true
```

The plugin defines defaults in Lua:

```lua
plugin.defaultConfig = {
	openScancode = 24,
	showPrices = true,
}
```

SRCC copies the defaults first, then applies values from `config.yml`. The plugin reads the result through `plugin.config`.

## Disabled plugins

`disabledPlugins.json` contains the file names of client plugins that should not start.

```json
[
  "noclip",
  "pngTest"
]
```

Use the server commands instead of editing this file by hand:

```text
/srcdisableplugin noclip
/srcenableplugin noclip
```

The server owns this file and sends it to clients. Plugin-specific settings stay in `config.yml`.

## Reloading config

When SRCC loads `config.yml` again, existing plugins receive their new `plugin.config` values. A plugin can listen to the `ConfigLoaded` hook when it needs to apply a setting at reload time.

## Mode settings and merge behavior

Plugins read `config.plugins.<fileName>`. Modes read `config.modes.<fileName>` through the same `plugin.config` interface:

```yaml
modes:
  race:
    showTimer: true
```

Merging is shallow: an explicit value replaces the entire default value for that key, including a nested table. Missing keys retain defaults. Reloading config updates plugin/mode config but does not replace a nonempty persistent mode with `defaultGameMode`.
