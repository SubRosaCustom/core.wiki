# Sub Rosa: Custom Core

Sub Rosa: Custom Core (SRCC) is the standard client-side Lua runtime for SRC. It gives server developers a plugin system, modes, hooks, input bindings, config loading, blips, and client-to-server events.

RosaServerCore runs on the server. SRCC runs inside the player's SRC client. A server can use both: keep RosaServerCore in the server's script tree and install SRCC under `subrosacustom/scripts/` for client sync.

You can run SRC without SRCC if you write your own client Lua runtime. Most servers should use SRCC.

## How it fits into SRC

- [`client`](https://github.com/SubRosaCustom/client) runs inside Sub Rosa and hosts client Lua.
- [`rs_integration`](https://github.com/SubRosaCustom/rs_integration) runs inside RosaServer and sends client files.
- `core` supplies the normal client Lua runtime and plugin system.
- [`rs_utils`](https://github.com/SubRosaCustom/rs_utils) gives RosaServer the native functions required by `rs_integration`.

Server gameplay stays authoritative. Client Lua should draw UI, handle input, play client effects, and request actions from the server. The server must check every request before it changes game state.

## Start here

Read [Installation](Installation), then [Plugins and modes](Plugins-and-modes).

Other pages:

- [Configuration](Configuration)
- [Hooks and events](Hooks-and-events)
- [Lua API](Lua-API)
- [Troubleshooting](Troubleshooting)

## Project layout

```text
main/       SRCC runtime
plugins/    client plugins
modes/      client modes
config.yml  optional client config
```

`main/init.lua` starts the runtime. Do not replace or rename the `main` files unless you also maintain your own client Lua entry point.

See [Versions and compatibility](Versions-and-compatibility) for the checked source revision and deployment limits.
