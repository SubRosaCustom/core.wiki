# Troubleshooting

## SRCC does not start

Check that `<clientRoot>/scripts/main/init.lua` exists and that `/srcstatus` counts the SRCC files.

Then check the client console for the first `[SRCC]` error. Fix that error before later messages, because one failed `main` file can stop the rest of the runtime.

## A plugin does not load

The entry path must be one of these:

```text
plugins/name.lua
plugins/name/init.lua
```

The file must start by reading the plugin object:

```lua
---@type Plugin
local plugin = ...
```

Check the client console for `Failed to load plugin` and the Lua error that follows it.

## Plugin config does not apply

The key under `config.plugins` must match the plugin file or directory name. It does not match `plugin.name`.

For `plugins/player_list.lua`, use:

```yaml
plugins:
  player_list:
    showPrices: true
```

`showPrices` is an example plugin-specific setting; the plugin must read it. A config key such as `enabledByDefault` does not control core plugin enablement. Use the server commands and synced disable list for that.

## A disabled plugin starts again

Run `/srcdisableplugin <file-name>` on the server. This updates `disabledPlugins.json` in the synced script root.

Do not keep a different local copy of `disabledPlugins.json`. The server copy is the source used for every client.

## A hook keeps running after reload

Use `plugin:addHook`, not a global `hook.add`, for plugin-owned hooks. Remove input bindings and other owned state in a disable handler.

Avoid storing plugin state in `_G`. Global values survive a plugin reload unless your code clears them.

## Client and server events do not arrive

Use the same event name on both sides. Names are case-sensitive.

Check that the player shows `hello=yes` and `bound=yes` in `/srcclients`. Then check both consoles for encoding or handler errors.

Do not send game userdata such as a `Player` or `Human` through an event. Send a stable ID or another supported value, then resolve it on the receiving side.

## Lua editor types are missing

Add the files under `.meta/template` to your Lua Language Server workspace library. Keep them on the same version as the SRCC runtime used by the server.

For missing resources, verify selected asset ownership before changing the Lua path; see [Drawing and models](Drawing-and-models). For unsupported standard libraries, see [Lua environment](Lua-environment). Check [Versions and compatibility](Versions-and-compatibility) when development-only APIs are missing.
