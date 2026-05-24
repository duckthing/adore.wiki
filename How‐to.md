A quick guide on how to do certain things.

### Working with physics
1. Create a physics world and put it into the Viewport options
```lua
function love.load()
	root = Adore
		:build({
			physicsWorld = love.physics.newWorld()
		})
end
```

2. Create physics objects
```lua
local function scene(parent)
	-- Create the RigidBody, and add a CollisionShape to it
	local rb = RigidBody()
	rb:addChild(CollisionShape(love.physics.newCircleShape(5))

	-- Or do this
	rb:newCollisionShape(love.physics.newCircleShape(5))
	--...
end
```

3. Control a player
```lua
local Player = RigidBody:extend()
Player.CLASS_NAME = "Player"

-- These get used in love.Body when instanced
Player.defaultFixedRotation = true
Player.defaultLinearDamping = 32

function Player:new(...)
	Player.super.new(self, ...)
	self.speed = 4500
end

function Player:physicsUpdate(dt)
	-- Interact with the love.Body inside of `:physicsUpdate` only!
	local x, y = Input:getVector("move")
	if x ~= 0 or y ~= 0 then
		local body = self.body
		local mass = body:getMass()
		body:applyForce(x * speed * mass, y * speed * mass)
	end
end
```

### Lighting
1. Put **all** of these options in the Viewport
```lua
function love.load()
	root = Adore
		:build({
		canvasSettings = {
			format = "rgba16f",
		},
		lightingSettings = {
			mode = "screenshadow", -- do "screen" to disable shadows
			ambientLight = {0.15, 0.15, 0.27}
		},
		allowPostProcessing = true,
		applyPostProcessing = true,
		includeStencil = true,
	})
end
```
2. Create lights
	* Light color and strength is determined by albedo and alpha. Color for lights can go past 1.
3. Create a `ShadowCaster2d` (if you enabled shadows)
```lua
local function scene(parent)
	-- Create the RigidBody, and add a CollisionShape to it
	local sc = ShadowCaster2d(
		-- The global position
		0, 0,
		-- The local points, ordered like {x1, y1, x2, y2, ...}
		{0, 0, 10, 0, 10, 10, 0, 10},
		-- The final point should be equal to the first point
		-- If not (as in this case), make `fill` equal to `true`
		true,
		-- If this object will move, make `transform` to make the points move with the object
		true
	)
	--...
end
```