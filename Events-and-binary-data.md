# Events and binary data

## Receive a server event

```lua
onServerEvent("mission.start", function(mission_id, title)
	print(mission_id, title)
end)
```

A plugin owns handlers that it registers while its entry file or enable handler runs. SRCC removes those handlers when the plugin stops.

## Send a client event

```lua
local sent = emitServerEvent("mission.accept", mission_id)
if not sent then
	plugin:warn("Event was not queued")
end
```

The server pair is:

```lua
src.onClientEvent("mission.accept", function(connection, mission_id)
	local player = src.getClientPlayer(connection)
	if not player then
		return
	end

	-- Check the mission and player on the server.
end)
```

## Supported values

- `nil`
- booleans
- numbers
- strings
- `SrcBlob` values

Tables and game userdata are not supported. Send separate values, JSON, or a blob.

## Create a blob

```lua
local bytes = string.pack(">I2I2", score_a, score_b)
emitServerEvent("score.update", blob(bytes))
```

## Read blob data

Blob offsets start at one:

```lua
onServerEvent("score.update", function(data)
	if data:size() < 4 then
		return
	end

	local score_a = data:readUShort(1)
	local score_b = data:readUShort(3)
	print(score_a, score_b)
end)
```

Available readers are:

| Method | Value |
| --- | --- |
| `readByte` | Signed 1-byte integer. |
| `readUByte` | Unsigned 1-byte integer. |
| `readShort` | Signed big-endian 2-byte integer. |
| `readUShort` | Unsigned big-endian 2-byte integer. |
| `readInt` | Signed big-endian 4-byte integer. |
| `readUInt` | Unsigned big-endian 4-byte integer. |
| `readLong` | Signed big-endian 8-byte integer. |
| `readULong` | Unsigned big-endian 8-byte integer. |
| `readFloat` | Big-endian 4-byte float. |
| `readDouble` | Big-endian 8-byte float. |

Get raw bytes:

```lua
local size = data:size()
local all_bytes = data:bytes()
local first_four = data:bytes(1, 4)
local same_slice = data:sub(1, 4)
```

The readers and slice functions return `nil` when the range is invalid.

## Load another config file

```lua
loadConfig("config-development.yml")
```

`loadConfig()` without an argument reads `config.yml`. It updates the global `config` table and runs `ConfigLoaded`.

## Internal event functions

Do not call functions that start with `__src_`. They join SRCC to the native client runtime.

Use `onServerEvent`, `emitServerEvent`, `blob`, `loadConfig`, and `discoverNewPlugins` instead.

## Queueing and transport

`emitServerEvent` returns queue acceptance, not proof of delivery or handler success. Ordinary event delivery is reliable and unordered. The encoded argument block has a maximum of 256 KiB, including serialization overhead, and the server can advertise a lower limit. Full queues and oversized payloads return `false`.

A disconnect discards pending transfers. If a request ran before the disconnect, the sender may not receive its result. Use explicit application replies and operation IDs for requests that must not execute twice. See [Versions and compatibility](Versions-and-compatibility) before using local-only latest-state events.
