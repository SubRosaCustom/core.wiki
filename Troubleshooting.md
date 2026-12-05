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

Check for Lua errors in your SRC script on the client. Start with the first error and fix it before debugging server events or drawing. For example, a mode entry begins with `local mode = ...` and registers hooks through `mode:addHook`. A plugin entry uses `local plugin = ...` and `plugin:addHook`. Mixing the two can stop the client entry file before its hooks are registered. The RosaServer console does not report that client-side failure.

## A rectangle appears briefly or never draws

Register the rectangle in `DrawUI`, and check that the visibility flag remains true while the panel is open. Call `renderer:drawRectangle2D(...)` with a colon so Lua supplies `self`. The drawing area uses virtual `1024 × 576` coordinates. See [Drawing and models](Drawing-and-models).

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

Add Core’s `.meta/template` directory to the Lua Language Server workspace library for client scripts. For server scripts, use the RosaServer and `rs_integration` metadata in the server workspace. For example, `src.setItemTypeModel` is declared in the integration’s `.meta/template/globals.lua`. Match the metadata to the version you run.

For missing resources, verify selected asset ownership before changing the Lua path; see [Drawing and models](Drawing-and-models). For unsupported standard libraries, see [Lua environment](Lua-environment). Check [Versions and compatibility](Versions-and-compatibility) when development-only APIs are missing.
