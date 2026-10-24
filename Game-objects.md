# Game objects

Client Lua can read current players, humans, items, vehicles, traffic cars, and type definitions. The server still owns game rules.

## Collection functions

```lua
print(players.getCount())
print(humans.getCount())
print(items.getCount())
print(vehicles.getCount())
print(trafficCars.getCount())
```

The length operator also returns the active count:

```lua
print(#players, #humans, #items, #vehicles)
```

Get all active values:

```lua
for _, player in ipairs(players.getAll()) do
	print(player.index, player.name)
end
```

The same `getAll()` form exists on `humans`, `items`, `vehicles`, `vehicleTypes`, `itemTypes`, `trafficCars`, and `textures`.

## Collection API list

| Function | Result |
| --- | --- |
| `players.getCount()` | Active player count. |
| `players.getAll()` | All active players. |
| `players.getByPhone()` | Player with one phone number, or `nil`. |
| `players.getNonBots()` | All active non-bot players. |
| `players.getBots()` | All active bots. |
| `humans.getCount()` | Active human count. |
| `humans.getAll()` | All active humans. |
| `items.getCount()` | Active item count. |
| `items.getAll()` | All active items. |
| `itemTypes.getCount()` | Valid item type count. |
| `itemTypes.getAll()` | All valid item types. |
| `itemTypes.getByName()` | Exact item type name lookup. |
| `vehicles.getCount()` | Active vehicle count. |
| `vehicles.getAll()` | All active vehicles. |
| `vehicles.getNonTrafficCars()` | Vehicles not owned by traffic cars. |
| `vehicles.getTrafficCars()` | Vehicles owned by traffic cars. |
| `vehicleTypes.getCount()` | Valid vehicle type count. |
| `vehicleTypes.getAll()` | All valid vehicle types. |
| `vehicleTypes.getByName()` | Exact vehicle type name lookup. |
| `trafficCars.getCount()` | Active traffic car count. |
| `trafficCars.getAll()` | All active traffic cars. |
| `textures.getCount()` | Texture slot count. |
| `textures.getAll()` | Every texture slot. |
| `textures.getAllValid()` | Every valid texture slot. |
| `textures.getByGLTextureID()` | Texture with one OpenGL texture ID. |

## Find players

```lua
local player = players.getByPhone(1234567)
local humans_only = players.getNonBots()
local bots_only = players.getBots()
```

## Local client state

```lua
if client.isInGame ~= 0 and client.player then
	print(client.player.name)
	print(client.ping)
	print(client.serverAddress, client.serverPort)
end
```

`client.human` is the human controlled by the local player. `client.spectatingHuman` is the current spectated human.

`client.camera` has `pos`, `rot`, and `fov`.

## HUD widgets

Move and scale built-in HUD widgets through `client.hud`:

```lua
client.hud.minimap.anchor = HudAnchor.TOP_RIGHT
client.hud.minimap.x = -20
client.hud.minimap.y = 20
client.hud.minimap.size = 180
```

Each widget has default fields that you can read when you need to restore the stock layout.

## Player methods

```lua
local action = player:getAction(0)
local button = player:getMenuButton(0)
```

Actions and menu buttons are currently opaque on the client. You can obtain the values, but their fields are not exposed yet.

## Human methods

```lua
local head = human:getBone(3)
local head_body = human:getRigidBody(3)
local primary_slot = human:getInventorySlot(0)
```

Bone and rigid body indexes use `0` through `15`. Inventory slot indexes use `0` through `6`.

```lua
if primary_slot.primaryItem then
	print(primary_slot.primaryItem.type.name)
end
```

## Item methods

Get a linked child item:

```lua
for index = 0, item.numChildItems - 1 do
	local child = item:getChildItem(index)
	print(child.type.name)
end
```

Write computer screen data:

```lua
computer:computerSetLine(0, "SRC TERMINAL")
computer:computerSetLineColors(0, string.rep(string.char(0x0F), 12))
computer:computerSetColor(0, 0, 0x1F)
```

Computer lines use indexes `0` through `31`. Columns use `0` through `63`.

## Item type methods

```lua
local magazine = itemTypes.getByName("M-16 Magazine")
local rifle = itemTypes.getByName("M-16")

if magazine and rifle then
	print(magazine:getCanMountTo(rifle))
	magazine:setCanMountTo(rifle, true)
end
```

The server should own persistent item type rules. A client-side change only affects that client.

## Vehicle methods

```lua
local broken = vehicle:getIsWindowBroken(0)
vehicle:setIsWindowBroken(0, true)

for index = 0, vehicle.numWheels - 1 do
	local wheel = vehicle:getWheel(index)
	print(wheel.spin, wheel.skid)
end
```

Window indexes use `0` through `7`. Wheel indexes use `0` through `6`, but only indexes below `vehicle.numWheels` are meaningful.

## Vehicle groups

```lua
local normal_vehicles = vehicles.getNonTrafficCars()
local traffic_vehicles = vehicles.getTrafficCars()
```

Each `TrafficCar` can have a real vehicle in `traffic_car.vehicle`. Check for `nil` before you use it.

## Rigid body methods

`bondTo`, `bondRotTo`, `bondToLevel`, and `collideLevel` are unsupported in the checked native client source (`3fe7bf6`). Calls throw Lua-visible errors; they are not harmless no-ops. The core source revision alone does not establish which native client binary a player runs. Do not build plugins around these methods without verified support in that client version.

## Full field list

Read [`types.lua`](https://github.com/SubRosaCustom/core/blob/47dda126fed8509bb3bd67cca68f8d9d3b22de82/.meta/template/types.lua) for every field on `Player`, `Human`, `Bone`, `RigidBody`, `Item`, `ItemType`, `Vehicle`, `VehicleType`, `TrafficCar`, `Wheel`, and `TextureDescriptor`.

Fields marked with a lock are read-only.
