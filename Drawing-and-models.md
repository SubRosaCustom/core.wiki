# Drawing and models

Screen-space UI uses a virtual `1024 × 576` coordinate space at every window resolution. Use `DrawUI` for HUD text and rectangles. Use `RenderFrame` for frame-level changes such as setting `client.sunAngle`.

## Draw text and rectangles

```lua
plugin:addHook("DrawUI", function()
	renderer:drawRectangle2D(20, 20, 260, 60, 0, 0, 0, 0.8)
	renderer:drawText("Hello", 32, 34, 18, 1, 1, 1, 1, 0)
end)
```

Other 2D shape functions are:

```lua
renderer:drawSquare2D(x, y, size, r, g, b, a)
renderer:drawRectangleRotated2D(x, y, width, height, yaw, r, g, b, a)
```

## Project a world position onto the map

`DrawMap` runs on the fullscreen map and the minimap after the map image draws. Pass the current hook transform to `renderer:getMapCoordinates` along with your world X and Z. It returns two map drawing coordinates.

```lua
---@type Plugin
local plugin = ...
local worldX, worldZ = 100, 200

plugin:addHook("DrawMap", function(originX, originZ, scale, mapX, mapY, yaw, minimap)
	local sx, sy = renderer:getMapCoordinates(worldX, worldZ, originX, originZ, scale, mapX, mapY, yaw)
	renderer:drawSquare2D(sx, sy, 4 * scale, 1, 0, 0, 1)
end)
```

The fullscreen map passes zero for `mapX`, `mapY`, and `yaw`. On the minimap these arguments supply its center and current map rotation. Use the hook's `scale` to convert world-sized markers to map size. For a fixed-size marker, pass a constant to `drawSquare2D`.

`DrawMapMarkers` has a separate signature. It can omit the minimap-only arguments, so use `DrawMap` for the example above. If a marker is offset or projects to `0, 0`, check that you supplied world X/Z and all five transform values from the same `DrawMap` call.

## Drawing world labels

Use `DrawWorldLabels` for custom labels during normal play. It runs after native player labels with depth writes off and the label font selected. Native game-mode helpers such as `client:drawSaviorLabels()` also belong in this pass.

## Convert a world position to the screen

```lua
local screen = renderer:worldToScreenPosition(human.pos, false)
if screen then
	renderer:drawText("Target", screen.x, screen.y, 14, 1, 0, 0, 1, 0)
end
```

Pass `true` when you also want positions outside the visible screen bounds.

## Draw 3D debug shapes

```lua
plugin:addHook("Draw3D", function()
	local start_pos = Vector(0, 10, 0)
	local end_pos = Vector(10, 10, 0)
	renderer:drawDebugLine3D(start_pos, end_pos, 1, 0, 0, 1)

	renderer:drawDebugWireBox3D(
		Vector(5, 10, 5),
		eulerAnglesToRotMatrix(0, 0, 0),
		1,
		2,
		1,
		0,
		1,
		0,
		1
	)
end)
```

`drawDebugSolidBox3D` uses the same arguments.

## Draw a debug batch

```lua
renderer:setDebugBatchColor(1, 1, 0, 1)
renderer:beginDebugBatch(1)
renderer:addDebugBatchVertex(Vector(0, 0, 0))
renderer:addDebugBatchVertex(Vector(0, 5, 0))
renderer:flushDebugBatch()
```

Primitive type `1` is `GL_LINES`. Primitive type `4` is `GL_TRIANGLES`.

Use `setDebugBatchTransform` and `resetDebugBatchTransform` to move a batch without changing every vertex.

## Load and draw a texture

```lua
local icon = renderer:loadTexture("texture/icon.png")

plugin:addHook("DrawUI", function()
	if icon then
		renderer:drawTexture(icon, 20, 20, 32, 32, 1, 1, 1, 1, 0)
	end
end)
```

`Texture.new(path)` and `Texture.loadFromFile(path)` call the same texture loader.

Alignment flags can be combined:

```lua
local flags = DrawTextureAlign.CENTER_X + DrawTextureAlign.CENTER_Y
renderer:drawTexture(icon, 512, 288, 32, 32, 1, 1, 1, 1, flags)
```

Use `drawTextureRotated2D` for a texture that rotates around its center.

## Draw a texture in the world

```lua
plugin:addHook("Draw3D", function()
	local rotation = eulerAnglesToRotMatrix(0, 0, 0)
	renderer:pushWorldTransform(Vector(0, 10, 0), rotation)
	renderer:drawWorldTexture(icon, -1, -1, 2, 2, 1, 1, 1, 1, 0)
	renderer:popWorldTransform()
end)
```

Every successful `pushWorldTransform` needs one `popWorldTransform`.

## Load and draw a CMO model

```lua
local model_id = renderer:loadCMO("data/model/custom_crate.cmo")

plugin:addHook("Draw3D", function()
	if model_id >= 0 then
		renderer:renderObject(
			model_id,
			Vector(0, 10, 0),
			eulerAnglesToRotMatrix(0, 0, 0),
			ColorRGBA(1, 1, 1, 1)
		)
	end
end)
```

`renderObject` also accepts a texture before the optional color. Alpha values below `1` use transparent model rendering.

## Load and use a font

```lua
local custom_font = renderer:loadFont("font/custom.ttf")
renderer.textFont = custom_font
```

Restore a stock font before you unload it:

```lua
renderer.textFont = fonts[0]
renderer:unloadFont(custom_font)
```

## Native menu widgets

Draw `renderer.menu` widgets inside a native menu hook, such as `DrawPlayerMenus` or `DrawMenuItems`.

```lua
local enabled = true
local amount = 5
local name = "Test"

plugin:addHook("DrawMenuItems", function()
	renderer.menu:text("Example settings")

	enabled = renderer.menu:checkbox("Enabled", enabled)
	amount = renderer.menu:intSlider("Amount", amount, 0, 10)
	name = renderer.menu:textInput("Name", name, 32)

	renderer.menu.nextMenuItemDisabled = not enabled
	if renderer.menu:button("Reset") then
		reset_settings()
	end

	if renderer.menu:button("Apply") then
		apply_settings()
	end

	renderer.menu:label("Restart required", 512, 540, 1, 5)
end)
```

Call menu methods with a colon, including `renderer.menu:comboBox(label, selectedIndex, options)`. Combo box options must be a dense Lua array starting at index 1; the selected index is zero-based (0 selects the first option).

Set `nextMenuItemDisabled` before a native menu item to disable that item. The value resets after the item is created.

`label` queues text at a screen position. The text is rendered after the menu items. Its arguments are text, X, Y, scale, and text alignment flags.

Use `beginScrollablePanel` and `endScrollablePanel` around menu items that need a clipped scrolling area.

## Asset ownership and model limits

Place the example model at `<clientRoot>/assets/plugins/<enabledPlugin>/data/model/custom_crate.cmo`, or under the active mode owner. The client sees `data/model/custom_crate.cmo`; only the `.cmo` suffix is optional in `loadCMO`. Bare-name or implicit-directory searches are not supported. See the integration [scoped asset guide](https://github.com/SubRosaCustom/rs_integration/wiki/Scoped-assets).

Lua CMO models share IDs 1001 through 1023. Loading returns `-1` on failure, including exhausted slots. Repeated names use the runtime cache; a plugin reload does not imply a fresh model budget.

## Clip screen drawing

```lua
plugin:addHook("DrawUI", function()
	renderer:beginScissor(20, 20, 260, 60)
	renderer:drawText("Clipped text", 32, 34, 18, 1, 1, 1, 1, 0)
	renderer:endScissor()
end)
```

Scissor rectangles use the 1024×576 canvas. Nested rectangles intersect; end each scope before leaving the drawing operation. Pair world transforms in the same way, restoring the prior scope rather than assuming default state.

## Recolor a texture

`Texture.color` returns a new texture whose color is the given red, green, blue and alpha (0-1) and whose shape comes from the source alpha. Black icons can be recolored. Call it with a dot, not a colon:

```lua
local icon = renderer:loadTexture("texture/icon.png")
local red_icon = icon.color(1, 0, 0, 1)
```

Repeated calls with the same color return the same texture. The result is a snapshot, so coloring an animation frame does not follow later frames. Drawing functions that take a color multiply it into the texture alpha.

## Project decals

`decals.create(options)` projects a texture onto the world, or onto a human, vehicle or item, and returns a `Decal`.

```lua
local decal = decals.create({
	texture = icon,
	pos = hit_position,
	normal = Vector(0, 1, 0),
	size = Vector(1, 1, 0.1),
	roll = 0,
	color = ColorRGBA(1, 1, 1, 1),
	blend = "alpha",
})

decal:setColor(ColorRGBA(1, 0, 0, 1))
decal:destroy()
```

| Option | Meaning |
| --- | --- |
| `texture` | Required. A valid texture. |
| `pos` | Required. World position of the decal centre, usually a hit position. |
| `normal` | Surface normal to project against. Defaults to up `(0, 1, 0)`. |
| `size` | Width, height and projection depth in world units. Defaults to `(1, 1, 0.1)`; each component must be between 0.001 and 64. Keep the depth small so the decal does not reach nearby surfaces. |
| `roll` | Rotation around the normal, in radians. Defaults to 0. |
| `color` | Tint multiplied with the texture. Defaults to white. |
| `blend` | `"alpha"` (default) draws the lit texture over the surface. `"multiply"` darkens it and keeps the scene lighting. |
| `attach` | A `Human`, `Vehicle` or `Item` to follow. Leave it out for a world decal. |
| `bone` | Human bone index 0-15 to follow, only with a human `attach`. Defaults to the bone nearest `pos`. |

`decals.getCount()` returns the number of live decals and `decals.clear()` destroys all of them. `Decal.isValid` becomes false once a decal is destroyed, evicted, or loses its owner. Decal counts are capped, and world decals are baked into per-surface canvases with a canvas budget, so the oldest decals can be evicted when a cap is reached.
