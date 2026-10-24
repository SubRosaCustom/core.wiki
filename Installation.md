# Installation

SRCC runs from the script directory that `rs_integration` sends to SRC clients.

## Requirements

These repositories and their wikis are private at the checked baseline. Sign in with an account that has repository access to view source, wiki pages, or release downloads. A signed-out browser can show 404 even when the link is correct.


- A working SRC server with [`rs_integration`](https://github.com/SubRosaCustom/rs_integration) and [`rs_utils`](https://github.com/SubRosaCustom/rs_utils).
- An empty or existing `<clientRoot>/scripts` directory.

The default `clientRoot` is `subrosacustom`.

## Steps

1. Download or clone the [`core` repository](https://github.com/SubRosaCustom/core).
2. Copy everything from the repository into `<clientRoot>/scripts`.
3. Keep the `main`, `plugins`, and `modes` directories together.
4. Start the server or run `/srcrefresh`.
5. Join with an SRC client.

The normal result looks like this:

```text
subrosacustom/
└── scripts/
    ├── main/
    │   └── init.lua
    ├── plugins/
    ├── modes/
    └── config.yml
```

`config.yml` is optional. SRCC uses an empty plugin config when the file does not exist.

## Check the installation

Open the server terminal and run `/srcstatus`. The script count must include the SRCC files.

Join the server and check the client console. SRCC prints messages with an `[SRCC]` or `[SRCC/Plugins]` prefix when it loads.

If the files changed while the server was running, use `/srcrefresh`. For one changed plugin, you can use `/srcreloadplugin <file-name>`.

## Updating

1. Stop editing the live copy.
2. Replace the old SRCC files with the new version.
3. Keep your own plugins, modes, and `config.yml`.
4. Run `/srcrefresh` or restart the server.
5. Join and test the parts your plugins use.

Do not mix `main` files from different SRCC versions. They load as one runtime and may depend on each other.

Client resources need a selected mode/plugin owner; see the integration [scoped asset guide](https://github.com/SubRosaCustom/rs_integration/wiki/Scoped-assets). Installing a loose `assets/sound` or `assets/texture` directory does not make it part of the general manifest.
