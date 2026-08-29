# Math, physics, and textures

## Vectors

```lua
local a = Vector(1, 2, 3)
local b = Vector(4, 5, 6)

local sum = a + b
local difference = b - a
local scaled = a * 2
local divided = b / 2
local inverse = -a
```

Vector methods:

```lua
a:add(b)
a:mult(2)
a:set(b)
a:cross(b)

local copy = a:clone()
local distance = a:dist(b)
local distance_squared = a:distSquare(b)
local length = a:length()
local length_squared = a:lengthSquare()
local dot = a:dot(b)

local block_x, block_y, block_z = a:getBlockPos()
a:normalize()
```

`distSquare` and `lengthSquare` avoid a square root. Use them for comparisons.

## Rotation matrices

```lua
local rotation = RotMatrix()
local copy = rotation:clone()
rotation:set(copy)

local forward = rotation:forwardUnit()
local up = rotation:upUnit()
local right = rotation:rightUnit()
```

`getForward`, `getUp`, and `getRight` are old names. Use the unit methods above.

SRCC also provides helpers in `main.util`:

```lua
local pitch_rotation = pitchToRotMatrix(pitch)
local yaw_rotation = yawToRotMatrix(yaw)
local roll_rotation = rollToRotMatrix(roll)
local rotation = eulerAnglesToRotMatrix(pitch, yaw, roll)
local pitch, yaw, roll = rotMatrixToEulerAngles(rotation)
local look_rotation = getRotMatrixLookingAt(start_pos, end_pos)
```

## Colors

```lua
local white = ColorRGBA(1, 1, 1, 1)
local transparent_red = ColorRGBA(1, 0, 0, 0.5)
```

Color components use values from `0` through `1`.

## Level blocks

```lua
local block = physics.getBlock(block_x, block_y, block_z)
```

Delete a block on the local client:

```lua
local deleted = physics.deleteBlock(block_x, block_y, block_z)
```

Server plugins should use `src.deleteBlock` so the server and all SRC clients receive the same change.

## Line intersection

Check the level:

```lua
local result = physics.lineIntersectLevel(start_pos, end_pos, false)
if result.hit then
	print(result.pos, result.normal, result.fraction)
end
```

Check one human:

```lua
local result = physics.lineIntersectHuman(human, start_pos, end_pos, 0.1)
```

Check one vehicle:

```lua
local result = physics.lineIntersectVehicle(vehicle, start_pos, end_pos, true)
```

The result can contain `hit`, `pos`, `normal`, `fraction`, `bone`, `face`, and `wheel`.

## Quick line checks

Use quick checks when you only need the nearest hit fraction:

```lua
local level_fraction = physics.lineIntersectLevelQuick(start_pos, end_pos, false)
local human_fraction = physics.lineIntersectHumanQuick(human, start_pos, end_pos, 0.1)
local vehicle_fraction = physics.lineIntersectVehicleQuick(vehicle, start_pos, end_pos, true)

local object, fraction = physics.lineIntersectAnyQuick(
	start_pos,
	end_pos,
	human,
	0.1,
	true
)
```

The first three quick functions return a fraction or `nil`. `lineIntersectAnyQuick` returns the nearest human or vehicle and its fraction. The object is `nil` when the nearest hit is the level or when nothing was hit.

Pass a human to ignore when the line starts from that human.

## Texture collections

```lua
print(textures.getCount())

for _, texture in ipairs(textures.getAllValid()) do
	print(texture.index, texture.width, texture.height)
end
```

Find a texture descriptor from an OpenGL texture ID:

```lua
local texture = textures.getByGLTextureID(gl_texture_id)
```

Load a synced PNG:

```lua
local texture = Texture.new("texture/icon.png")
local same_loader = Texture.loadFromFile("texture/icon.png")
```

Both functions return `nil` when loading fails.

## JSON

```lua
local encoded = json.encode({ name = "test", value = 10 })
local decoded = json.decode(encoded)
```

Use `pcall` when the string comes from an untrusted source and invalid JSON is expected:

```lua
local ok, decoded = pcall(json.decode, encoded)
if not ok then
	print(decoded)
end
```
