# Ressurser

Demo-prosjekt frå Godot: https://godotengine.org/asset-library/asset/2752

VehicleBody3D: https://docs.godotengine.org/en/stable/classes/class_vehiclebody3d.html

VehicleWheel3D: https://docs.godotengine.org/en/stable/classes/class_vehiclewheel3d.html#class-vehiclewheel3d

Bruk **Jolt Physics** (skal vere standard) -> Project -> Project Settings -> Physics -> 3D -> Physics Engine -> Jolt Physics

# Bil
1. Node3D som base
2. Legg til VehicleBody3D under
   1. Flytt litt opp (eks. y = 0.22)
   2. Under RigidBody -> legg til Physics Material
      1. Friction = 0.5 (verdiar kan ein leke seg med!)
   3. Center of mass -> Custom
3. Legg til 4 VehicleWheel3D under VehicleBody
   1. Under kvart hjul, legg til MeshInstance3D med noko shape (eks. torus / sylinder)
   2. NB! Husk å plassere dei over bakken (0) slik at ikkje mesh + hjul er under 0 (helst litt over)
      1. Eks. 0.115 y
   3. Redigere parametre:
      1. VehicleBody3D Motion
         1. Framhjul: Traction + steering
         2. Bakhjul: Traction
         3. Kan teste med 4W og 2W drive
      2. Wheel:
         1. Roll Influence: 0.4
         2. Radius: 0.25
            1. **NB! Burde vere *litt* større enn mesh**
         3. Friction Slip: 1.0
      3. Suspension:
         1. Travel: 2
         2. Stiffness: 40
      4. Damping:
         1. Compression: 0.88
      5. Kan teste her!
   4. Gjerne kopier, men husk å gå på meshinstance og **trykke make unique på mesh!** (høgreklikk)
4. Legg til CollisionShape3D under vehiclebody med BoxShape. Ca. framme til bak, mellom hjula!
5. Legg til eit kamera på bilen, bak / over
6. Legg til input maps (project -> project settings -> input map)
   1. "accelerate" (W / Up)
   2. "reverse" (S / Down)
   3. "turn_left" (A / Left)
   4. "turn_right" (D / Right)
7. Legg til eit script på bilen:

GDscript kode (henta frå eksempel-prosjektet over!):
```
extends VehicleBody3D

const STEER_SPEED = 1.5
const STEER_LIMIT = 0.4
const BRAKE_STRENGTH = 2.0

@export var engine_force_value := 40.0

var previous_speed := linear_velocity.length()
var _steer_target := 0.0

func _physics_process(delta: float):
	var fwd_mps := (linear_velocity * transform.basis).x

	_steer_target = Input.get_axis(&"turn_right", &"turn_left")
	_steer_target *= STEER_LIMIT

	if abs(linear_velocity.length() - previous_speed) > 1.0:
		# Sudden velocity change, likely due to a collision. Play an impact sound to give audible feedback,
		# and vibrate for haptic feedback.
		# Input.vibrate_handheld(100)
		# for joypad in Input.get_connected_joypads():
			# Input.start_joy_vibration(joypad, 0.0, 0.5, 0.1)

	# Automatically accelerate when using touch controls (reversing overrides acceleration).
	if DisplayServer.is_touchscreen_available() or Input.is_action_pressed(&"accelerate"):
		# Increase engine force at low speeds to make the initial acceleration faster.
		var speed := linear_velocity.length()
		if speed < 5.0 and not is_zero_approx(speed):
			engine_force = clampf(engine_force_value * 5.0 / speed, 0.0, 100.0)
		else:
			engine_force = engine_force_value

		if not DisplayServer.is_touchscreen_available():
			# Apply analog throttle factor for more subtle acceleration if not fully holding down the trigger.
			engine_force *= Input.get_action_strength(&"accelerate")
	else:
		engine_force = 0.0

	if Input.is_action_pressed(&"reverse"):
		# Increase engine force at low speeds to make the initial reversing faster.
		var speed := linear_velocity.length()
		if speed < 5.0 and not is_zero_approx(speed):
			engine_force = -clampf(engine_force_value * BRAKE_STRENGTH * 5.0 / speed, 0.0, 100.0)
		else:
			engine_force = -engine_force_value * BRAKE_STRENGTH

		# Apply analog brake factor for more subtle braking if not fully holding down the trigger.
		engine_force *= Input.get_action_strength(&"reverse")

	steering = move_toward(steering, _steer_target, STEER_SPEED * delta)

	previous_speed = linear_velocity.length()

```

# Veg
StaticBody3D med mesh (eks. plane) og collision (trimesh)

# Is
Samme som veg, men legg til Physics Material på StaticBody3D. Reduser friksjon og test.

TODO MEIR!