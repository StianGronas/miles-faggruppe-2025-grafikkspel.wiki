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

<details>
<summary><h2>Step by step tutorial</h2></summary>

NB! Not tested in 2D but should be the same

### Try to do it on your own first ;)

### 1. Wall scene
1. Create new scene (Scene -> New Scene)
2. Let the root node be a `StaticBody` (2D/3D)
3. Add a `MeshInstance` as a child
4. Select the `MeshInstance`, and in the **Inspector** under **Mesh** add a new `BoxMesh`
5. Click on the "image" of the mesh to show properties of the mesh and edit the **Size** property so the mesh is a long and slim rectangle. Ex. values I used in 3D were (x: 2.0, y: 0.1, z: 0.1)
   - You could also edit the mesh by editing the **Scales** values under **Transform** on the `MeshInstance`
6. The `StaticBody` also needs a collision, which you could create manually, or you can select the `MeshInstance` in the **Scene tree**, click on the **Mesh** button in the middle of the screen right above the viewport -> **Create Collision Shape** -> **Sibling** & **Single Convex**
   1. If created manually - it needs to be as big or bigger than the mesh (collision has a blue outline) or else the ball will go inside the mesh before bouncing
7. Save the scene and name it "Wall"

### 2. Game scene
1. Create new Scene
2. Let root node be a `Node` (the basic "object" of Godot - does not have transform properties that a `Node2D/3D` has)
3. From the **FileSystem** drag the `Wall.tscn` into the Scene tree (or right-click -> **Instantiate Child Scene..** and select the wall scene)
4. Position the walls so that there is some distance between them
   1. If you are using 3D - let one axis always be the same for ALL nodes. In my case Z = 0 for all nodes since the nodes are positioned on the X-Y axis
   2. I used Y = 0 for the bottom wall, and Y = 1 for the top wall (with both X and Z = 0)
5. For 3D (or if using `Camera2D`):
   1. Add a `Marker3D` (`Camera2D` -> `Marker2D`) as a child node to the root
   2. Add a `Camera3D` as a child to the marker. Select the camera and in the inspector set the **Projection** property to be **Orthogonal** (https://learnwebgl.brown37.net/08_projections/projections_introduction.html)
   3. In the viewport, select **View** -> **2 Viewports**
   4. Then Select the **Camera** in the Scene tree and check the **Preview** in one of the viewports.
   5. Position the camerapivot so that everything is shown in the preview
   6. If the camera preview is too dark, add an **Environment** on the camera and edit some properties. Ex. **Ambient Light**: `Source = Sky`, `Color = White`, `Sky Contribution = 0.0`. Test out different settings to something you like :)

</details>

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

<details>
<summary><h2>Step by step tutorial</h2></summary>

### Try to do it on your own first ;)

### Paddle scene
1. Add new Scene
2. Use `CharacterBody` as the root node
3. Add a `MeshInstance` as a child, and add a new box mesh to this node. Edit the sizes of the material
   1. If you want to edit the color of the node you can add a **Material** to the **Mesh** in the **Inspector**. Then click the material image and under **Albedo** you can edit the color.
4. Add a `CollisionShape` as a sibling (Mesh button in the viewport when selecting the `MeshInstance` or make it manually)
5. Save the scene (and call it "Paddle" or something)
6. Add inputs to the input map:
   1. Project -> Project Settings -> Input Map
      1. ex. paddle_up_left = W
      2. ex. paddle_down_left = S
      3. paddle_up_right = "Up" (arrow up)
      4. paddle_down_right = "Down" (arrow down)
7. Add a script to the root node -> right-click -> **Attach Script**
   1. Select your lanugage
   2. Let inherits be default
   3. Check the Template option and select **CharacterBody: Basic Movement**
8. Add a speed property (C#):
   ```
   [Export]
   public float Speed = 2.0f;
   ```
   `[Export]` or `@export` allows you to change the value in the Godot editor (C# needs to build project for it to show up).
9. In the `_PhysicsProcess` function edit the script:
   1. Check if you are pressing up/down with `Input.IsActionPressed("paddle_(up/down)_left")
   2. Set the paddle's velocity in the up/down direction:
      1. C#, **Up**: `Velocity.Y = Speed;`
      2. **Down**: `Velocity.Y = -Speed;`
      3. Replace Y with your vertical axis
   3. Use `MoveAndCollide` instead of `MoveAndSlide` to not slide along the walls:
      1. `MoveAndCollide(Velocity * (float)delta);` We multiply with delta so the increase is consistent even if framerate varies
   4. See my script for a full example: https://github.com/StianGronas/miles-faggruppe-grafikkspel-2025-stian/blob/main/pong/Paddle.cs
10. You can also add a property for if the paddle is on the left or right side to use different inputs so you can ex. control the left with W and S and the right with Arrow Up and Arrow Down
11. Add 2 paddles to the main scene and set one as the left and one as the right paddle (ex. I used a bool "IsLeftPaddle")
12. Run the project and check if you can move both the paddles up and down and that they collide with the wall and does not slide/go through it

</details>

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

<details>
<summary><h2>Step by step tutorial</h2></summary>

### Try to do it on your own first ;)

### Ball scene
1. Create the ball the exact same way you created the paddle scene, but make it a square and smaller (a sphere should also work)
2. Create a script with the same movement template as the paddle
   1. See my script: https://github.com/StianGronas/miles-faggruppe-grafikkspel-2025-stian/blob/main/pong/Ball.cs
   2. To avoid it moving when running the game you can check if ex. "Space" is pressed ("ui_select" input) in `_Process`
   3. You can set a random direction when pressing space:
      ```
      private void SetRandomDirection()
      {
        var randomX = GD.Randf() >= 0.5f ? 1f : -1f;
        var randomY = GD.RandRange(-0.3f, 0.3f);
        directionVelocity = new Vector3(randomX, (float)randomY, 0).Normalized() * Speed;
      }
      ```
   4. And using this in `_PhysicsProcess`:
      ```
      Vector3 velocity = Velocity;
      if (hasStarted)
      {
        velocity = directionVelocity;
      }

      Velocity = velocity;
      ```
   5. Here we need to use the result from the `MoveAndCollide` function to handle how to set the new direction
   6. You get the collider (the node of the object you collide with) with `collision.GetCollider()`
   7. If the collider is a paddle (`collider is Paddle` or whatever you named your paddle class):
      1. We find the direction **from** the center of the paddle **to** the position of the ball: `var newDirection = paddle.GlobalPosition.DirectionTo(this.GlobalPosition);` (we use `GlobalPosition` to get the global position. The normal position is local to the node and is in a "different coordinate system")
      2. We then update the balls direction: `directionVelocity = new Vector3(newDirection.X, newDirection.Y, 0).Normalized() * Speed;` (`.Normalized()` normalizes the vector to a 1 unit length vector to only include the direction and not speed/rotation. We then multiply this with the speed. In 3D I only use X and Y since Z is the axis where everything needs to be 0).
      3. This makes it so that the further out on the paddles the ball hit, the larger the angle of the "bounce" direction is.
   8. If the collider is a wall (`collider is StaticBody3D` - my walls extend the `StaticBody3D` class but you could also use `is Wall`):
      1. Here we update the direction of the ball by using the `.Bounce` function on existing direction of the ball. We use the normal of the collision (the normal of the side you hit on the wall). `directionVelocity = directionVelocity.Bounce(collision.GetNormal());`
   9. Run the game and see if you can get the ball to bounce on the walls and the paddles. If you miss the paddle it will continue outside the camera "forever" until you restart the game.

</details>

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