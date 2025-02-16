# Pong

## About

See wikipedia for Pong: https://en.wikipedia.org/wiki/Pong

Example of game (web version): https://www.ponggame.org/

20 Games Challenge page: https://20_games_challenge.gitlab.io/games/pong/
- Has goals (will be listed here with tips)
- Stretch goals (will be listed here but no tips)
- Showcases from other people usually with code in different engines - but try yourself first!

## 0.1 Setup

Newest Godot version: https://godotengine.org/download
- External editor (GDScript): https://docs.godotengine.org/en/stable/tutorials/editor/external_editor.html
- Beta/dev version: https://godotengine.org/download/archive/

.NET 8.0 SDK or newer if using the .NET version (limitation: cannot export to web)
- See here for setting up an external editor: https://docs.godotengine.org/en/stable/tutorials/scripting/c_sharp/c_sharp_basics.html#doc-c-sharp-setup-external-editor

## 0.2 Helpful tutorials/wiki pages (for Godot concepts):
- Physics: https://docs.godotengine.org/en/stable/tutorials/physics/physics_introduction.html
- 3D:
  - https://docs.godotengine.org/en/stable/getting_started/first_3d_game/index.html
  - https://www.youtube.com/watch?v=ke5KpqcoiIU
- 2D:
  - https://docs.godotengine.org/en/stable/getting_started/first_2d_game/index.html
  - https://www.youtube.com/watch?v=LOhfqjmasi0

## 0.3 Using 3D
There are some nodes which are exclusive to 2D or 3D, but it will mostly be the same so use whatever you want. BUT remember to "lock" one of the axes in 3D (X, Y or Z depending on what "way"/axis your game is set up on) so the paddle / ball cannot get velicity in that direction/axis.

## 0.4 Camera
#### 2D
Follow the initial tutorial here: https://docs.godotengine.org/en/stable/getting_started/first_2d_game/01.project_setup.html

The viewport / display options will set the game area / window (select some 4:3 or 16:9 (landscape) aspect ratio instead of the one in the guide. Ex. 1280 x 720 or 800 x 600 - see: https://en.wikipedia.org/wiki/List_of_common_display_resolutions)

#### 3D
See this part of the 3D tutorial here: https://docs.godotengine.org/en/stable/getting_started/first_3d_game/03.player_movement_code.html#adding-a-camera

Using *"orthogonal"* projection works best here (Inspector when selecting the camera node).

## Goals

### 1. Create an arena with two walls and a divider

#### Walls:
Use nodes which uses the physics engine, like `StaticBody`:
- 2D: https://docs.godotengine.org/en/stable/classes/class_staticbody2d.html
- 3D: https://docs.godotengine.org/en/stable/classes/class_staticbody3d.html
- Useful for things that are not moved by external forces (like walls)

StaticBodies needs a `CollisionShape` as a child:
- 2D: https://docs.godotengine.org/en/stable/classes/class_collisionshape2d.html
- 3D: https://docs.godotengine.org/en/stable/classes/class_collisionshape3d.html
- Add a shape by selecting the shape, and in the *Inspector* add a new shape on the *Shape* property
- Edit the shape to be the same as the sprite/polygon/mesh, or generate from the mesh (see below)

You also need a `Sprite/Polygon/Mesh` to show something (child to the `StaticBody`):
- 2D:
  - https://docs.godotengine.org/en/stable/classes/class_sprite2d.html
  - https://docs.godotengine.org/en/stable/classes/class_meshinstance2d.html
  - https://docs.godotengine.org/en/stable/classes/class_polygon2d.html ??
- 3D:
  - https://docs.godotengine.org/en/stable/classes/class_meshinstance3d.html
- For `MeshInstances`: Add a mesh by selecting it, and in the *Inspector* add a new mesh (ex. a `BoxMesh`)
- Meshes can also generate the collision: Select the mesh in the scene tree -> *Mesh* option in the "main view" toolbar -> *Create Collision Shape*

You probably do not need any code for the wall.

Example tree structure:
- `StaticBody`
  - `CollisionShape`
  - `MeshInstance`

Use the *Transform* portion of nodes to resize the walls. For meshes you can also change the *MeshInstance* -> *Mesh* -> *Size* property

#### Divider:
Use something that is visible but does not interact with the physics engine (or skip it):
- A simple `Sprite/Polygon/Mesh` will work?
- You could also use something that will interact with physics, but turn off all the Layers under the Collision options (or use a different layer)

### 2. Add a paddle on either end of the play field. Use player inputs to move the paddles up and down

Use **CharacterBody**:
- https://docs.godotengine.org/en/stable/tutorials/physics/using_character_body_2d.html
- 2D: https://docs.godotengine.org/en/stable/classes/class_characterbody2d.html#
- 3D: https://docs.godotengine.org/en/stable/classes/class_characterbody3d.html#
- CharacterBodies also needs a `CollisionShape` and a `Sprite/Polygon/Mesh`.

Script:
- Use the *"CharacterBody: Basic Movement"* template when creating the script
- This is a physics object, so write code in `PhysicsProcess`
- It could be useful to set a flag or set the "action" strings via external variables using the `[Export]` (C#) / `@export` annotations: https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_exports.html
  - Set up inputs in Project -> Project Settings -> Input Map
  - Can create a common paddle scene and use it for both sides (with different inputs), or create the paddle twice
- Use the `MoveAndCollide()` / `move_and_collide()` method to stop at the walls (no need to hardcode stopping points)
  - See this example: https://docs.godotengine.org/en/stable/tutorials/physics/using_character_body_2d.html#movement-and-walls

### 3. Add a ball that moves around the playfield and bounces off of the paddles and walls

Use `CharacterBody` or `RigidBody`
- https://docs.godotengine.org/en/stable/tutorials/physics/rigid_body.html#doc-rigid-body

Script:
- Use the template for `Characterbody` if you used that
- Can be useful to set a flag on input (ex. pressing space) to start the game (use signals / methods if starting via UI)
- Use `MoveAndCollide` and use the returned collision object
- Wall bounce:
  - Use the `Bounce` method on the _Velocity (Vector2D/3D) using the collisions normal, ex: `_Velocity = _Velocity.Bounce(collision.GetNormal());` (will bounce with the same angle as it hit the wall)
    - https://docs.godotengine.org/en/stable/classes/class_vector2.html#class-vector2-method-bounce
    - https://docs.godotengine.org/en/stable/classes/class_vector3.html#class-vector3-method-bounce
- Paddle bounce:
  - There are multiple ways to do this (think angles / vector math)
  - An example is using the direction from the ball's global position to the paddle's global position, normalizing this and multiplying with the ball speed (we normalize the direction vector to not change the speed)
    ```
    var newDirection = paddle.GlobalPosition.DirectionTo(this.GlobalPosition);
    ```
- Also see: https://docs.godotengine.org/en/stable/tutorials/physics/using_character_body_2d.html#movement-and-walls

### 4. Detect when the ball leaves the playfield. Assign a point to the player who scored

Use **Area**s:
- https://docs.godotengine.org/en/stable/classes/class_area2d.html
- https://docs.godotengine.org/en/stable/classes/class_area3d.html
- Position and size it behind the paddle
- Connect a method to the `area_entered` signal emitted from this to detect when it leaves:
  - Reset the ball position to the center
  - Give it a random direction?
  - Give a score point (see goal 5.)
- If your paddle overlaps, use another mask for collision to avoid area_entered signals emitting when paddle enters and update the ball to interact with this layer as well

### 5. Track and display the score for each player

A main script can contain the score, and has methods/signals for updating the score the childs can use.

Use UI nodes: https://docs.godotengine.org/en/stable/tutorials/ui/index.html

Also see: https://docs.godotengine.org/en/stable/getting_started/first_2d_game/06.heads_up_display.html

## Stretch goals

- Write an AI script that can follow the ball so you can play with only one player.
  - Hint: Following the ball with a paddle is easy, but it makes the opponent impossible to beat. You might want to make the AI less than perfect somehow.
- Add a menu and allow the player to reset the game.
  - https://docs.godotengine.org/en/stable/getting_started/first_2d_game/06.heads_up_display.html#
- Add some basic sounds. Play a sound every time the ball collides with something, and every time a player scores.
  - https://docs.godotengine.org/en/stable/getting_started/first_2d_game/07.finishing-up.html#sound-effects
  - https://docs.godotengine.org/en/stable/tutorials/audio/index.html