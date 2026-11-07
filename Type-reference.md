# Type reference

This page shows where every SRC client Lua type comes from and how you normally get it.

Read [`types.lua`](https://github.com/SubRosaCustom/core/blob/2d5df44650f95a6c86c7de374c04e7bb738e6c17/.meta/template/types.lua) for every field and its exact type. A locked field is read-only.

## Math and color types

| Type | Create or access |
| --- | --- |
| `Vector` | `Vector(x, y, z)` |
| `RotMatrix` | `eulerAnglesToRotMatrix(pitch, yaw, roll)` |
| `ColorRGBA` | `ColorRGBA(r, g, b, a)` |

```lua
local position = Vector(10, 20, 30)
local rotation = eulerAnglesToRotMatrix(0, math.pi, 0)
local color = ColorRGBA(1, 0.5, 0, 1)
```

## Local client types

| Type | Access |
| --- | --- |
| `SrcLocalClient` | Global `client` |
| `SrcCamera` | `client.camera` |
| `SrcHudWidgets` | `client.hud` |

```lua
if client.player then
	print(client.player.name)
end

print(client.camera.pos)
print(client.camera.fov)
```

`SrcLocalClient` also contains the local human, spectated human, game state, menu state, ping, server address, input values, and HUD table.

## HUD widget types

| Type | Use |
| --- | --- |
| `SrcPointWidget` | HUD item with position and anchor. |
| `SrcTextWidget` | HUD text with size, alignment, and color. |
| `SrcScaleWidget` | HUD item with position and scale. |
| `SrcMinimapWidget` | Minimap position and size. |
| `SrcProgressBarWidget` | Progress bar position, width, and height. |
| `SrcStaminaBarWidget` | Stamina bar position, size, and spacing. |
| `SrcCrosshairWidget` | Crosshair position, size, gap, and color. |
| `SrcInventoryWidgets` | Inventory widget positions and scale. |

Every HUD widget has `default` fields for its stock values.

```lua
local minimap = client.hud.minimap

minimap.anchor = HudAnchor.TOP_RIGHT
minimap.x = -20
minimap.y = 20
minimap.size = 180
```

Restore it:

```lua
minimap.anchor = minimap.defaultAnchor
minimap.x = minimap.defaultX
minimap.y = minimap.defaultY
minimap.size = minimap.defaultSize
```

## HUD constants

`HudAnchorGlobal` is the type of the global `HudAnchor` table.

```lua
local topLeft = HudAnchor.TOP_LEFT
local topCenter = HudAnchor.TOP_CENTER
local topRight = HudAnchor.TOP_RIGHT
local centerLeft = HudAnchor.CENTER_LEFT
local center = HudAnchor.CENTER
local centerRight = HudAnchor.CENTER_RIGHT
local bottomLeft = HudAnchor.BOTTOM_LEFT
local bottomCenter = HudAnchor.BOTTOM_CENTER
local bottomRight = HudAnchor.BOTTOM_RIGHT
```

`DrawTextureAlignGlobal` is the type of `DrawTextureAlign`:

```lua
local centerX = DrawTextureAlign.CENTER_X
local right = DrawTextureAlign.RIGHT
local centerY = DrawTextureAlign.CENTER_Y
local bottom = DrawTextureAlign.BOTTOM
```

## Renderer types

| Type | Access |
| --- | --- |
| `SrcRenderer` | Global `renderer` |
| `SrcRendererMenu` | `renderer.menu` |
| `NativeFont` | `fonts[index]` or `renderer:loadFont()` |
| `TextureDescriptor` | `textures[index]` or `Texture.new()` |

```lua
local texture = Texture.new("texture/icon.png")
local font = renderer:loadFont("font/custom.ttf")

renderer.textFont = font
```

Use `SrcRendererMenu` in native menu contexts such as `DrawMenuItems` and `DrawPlayerMenus`. `PostDrawMenuItems` also supports post-menu drawing. Check the hook metadata for context and return-value rules; `DrawPlayerMenus` does not suppress native menu drawing.

## Sound and particle types

| Type | Access |
| --- | --- |
| `SrcSounds` | Global `sounds` |
| `AudioEmitter` | Result of `sounds:playSound()` |
| `Particle` | Result of `particle.new()` |

```lua
local sound_id = sounds:loadSound("sound/alert.wav")
local emitter = sounds:playSound(sound_id)

if emitter then
	emitter:stop()
end
```

## Player and human types

| Type | Access |
| --- | --- |
| `Player` | `players[index]`, `players.getAll()`, or `client.player` |
| `Human` | `humans[index]`, `humans.getAll()`, or `player.human` |
| `Bone` | `human:getBone(index)` |
| `InventorySlot` | `human:getInventorySlot(index)` |
| `Action` | `player:getAction(index)` |
| `MenuButton` | `player:getMenuButton(index)` |

`Action` and `MenuButton` are opaque in the current client runtime. Their fields are not exposed yet.

## Physics and world object types

| Type | Access |
| --- | --- |
| `RigidBody` | `human:getRigidBody()`, `item.rigidBody`, or `vehicle.rigidBody` |
| `Item` | `items[index]` or `items.getAll()` |
| `ItemType` | `item.type`, `itemTypes[index]`, or `itemTypes.getByName()` |
| `Vehicle` | `vehicles[index]` or `vehicles.getAll()` |
| `VehicleType` | `vehicle.type`, `vehicleTypes[index]`, or `vehicleTypes.getByName()` |
| `TrafficCar` | `trafficCars[index]` or `trafficCars.getAll()` |
| `Wheel` | `vehicle:getWheel(index)` |

```lua
for _, vehicle in ipairs(vehicles.getAll()) do
	print(vehicle.index, vehicle.type.name, vehicle.health)
end
```

## Intersection result

`LineIntersectResult` is returned by the full physics intersection functions:

```lua
local result = physics.lineIntersectLevel(start_pos, end_pos, false)

if result.hit then
	print(result.pos)
	print(result.normal)
	print(result.fraction)
end
```

The result can also contain a human bone index, vehicle face index, or vehicle wheel index.

## Event binary type

`SrcBlob` is returned when an event receives bytes wrapped with `blob()` or `src.blob()`.

```lua
onServerEvent("binary.example", function(data)
	print(data:size())
	print(data:bytes())
end)
```

## Internal event result

`SrcServerEventDispatchResult` is returned by the internal client event dispatcher. Its status is `processed`, `no_handler`, `decode_error`, or `handler_error`.

Plugins should not call the internal dispatcher. Use `onServerEvent` instead.
