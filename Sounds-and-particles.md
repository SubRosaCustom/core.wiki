# Sounds and particles

## Load a sound

Put a WAV file under an enabled client plugin owner. This example requires `scripts/plugins/alerts.lua`:

```text
assets/plugins/alerts/sound/alert.wav
```

Load it once:

```lua
local alert_sound = sounds:loadSound("sound/alert.wav", 1.0)
assert(alert_sound >= 0, "Failed to load alert sound")
```

The second argument controls the maximum audible distance factor.

## Play a local sound

```lua
local emitter = sounds:playSound(alert_sound, 1.0, 1.0)
```

The sound follows the listener. Stop it through the returned emitter:

```lua
if emitter then
	emitter:stop()
end
```

## Play a world sound

```lua
local emitter_id = sounds:playSound3D(
	alert_sound,
	Vector(0, 10, 0),
	0.8,
	1.0
)
```

Stop it later:

```lua
if emitter_id >= 0 then
	sounds:stopSound(emitter_id)
end
```

Volume `1.0` and pitch `1.0` use the normal sound values.

## Create a native particle emitter

```lua
local puff = particle.new("example_puff")
puff.type = 2
puff.lifeTime = 1.2
puff.startSize = 0.2
puff.gravity = -0.003
puff.damping = 0.98
puff.maxParticles = 128
```

Emit particles:

```lua
local emitted = puff:emit(
	Vector(0, 10, 0),
	Vector(0, 0.03, 0),
	12
)
```

Particle types are `1` for blood, `2` for puff, `5` for trail, and `6` for a custom sprite.

## Create a sprite particle

```lua
local spark_texture = Texture.loadFromFile("texture/spark.png")
local spark = particle.new("example_spark")

spark.type = 6
spark.texture = spark_texture
spark.lifeTime = 0.8
spark.startSize = 0.15
spark.endSize = 0.02
spark.gravity = -0.001
spark.damping = 0.96
spark.rotation = 0
spark.rotationSpeed = 2.0
spark.blend = 1
spark.maxParticles = 256
spark.red = 1.0
spark.green = 0.6
spark.blue = 0.1
spark.alpha = 1.0
```

Type `6` requires a valid texture. Blend `0` uses alpha blending. Blend `1` uses additive blending.

## Create a trail

For type `5`, the position is the trail end and the velocity argument is the trail start:

```lua
local trail = particle.new("example_trail")
trail.type = 5
trail.lifeTime = 0.5
trail.startSize = 0.05

trail:emit(end_pos, start_pos, 1)
```

Particle setters reject invalid values. Keep size and lifetime values above zero. Keep `maxParticles` between `1` and `2048`.

Continue using the logical path `sound/alert.wav` in Lua. For mode-owned sounds, use the active mode owner instead; see the integration [scoped asset guide](https://github.com/SubRosaCustom/rs_integration/wiki/Scoped-assets). Stop emitters that your plugin owns when it disables, and reacquire resources after a full runtime rebuild.
