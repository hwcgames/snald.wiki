This page documents the behavior of the "Entities" that can be placed in the level.

## Player

The "Player" entity defines the player's position and features. Only one "Player" entity should exist.

* "angle" sets the player's starting angle.
* "min_angle" and "max_angle" set the range of angles the player can look.

## Player Bounds

Unused. At one point, these entities marked the limits of the player's field of view.

## Animatronic Position

The "AnimatronicPosition" entity defines a position that a character can move to.

* "animatronic_id" stores the id of the character to which this position corresponds.
* "angle" sets the character's facing angle.
* "animation" sets the animation that the character should use.
* "room_id" stores the id of the room the position is in.
* "state_id" stores the numerical ID of the state. If multiple states exist with the same ID, one of them will be chosen at random.

## Light

The "SnaldLight" entity places a light with extra SNALD-specific functionality. It mustn't be confused with the "Light" entity, which has none of the extra functionality.

* "always_on" determines whether the light should always be powered on.
* "buzz" stores the path to the sound effect that will play when the light flickers. Can be empty.
* "circuit" stores the circuit to which the light should listen.
* "energy" determines the brightness of the light.
* "flicker_below" determines the power threshold below which the light will flicker.
* "flicker_chance" determines the chance of flickering each frame.
* "instant_on" causes the light to instantly turn on when activated, instead of slowly getting brighter.
* "power" determines the light's power consumption per tick. If "instant_on" is enabled, this amount of power will be instantly subtracted from the total.
* "radius" determines the distance the light will travel.

## Button

The "SnaldButton" entity places a button, which controls a circuit.

* "circuit" stores the name of the circuit the button controls.

## Door

The "SnaldDoor" entity places a door, which opens and closes according to a circuit.

* "affects_temperature" sets whether a door is a window which affects the temperature.
* "circuit" sets which circuit controls the door.
* "easing" controls the door's interpolation.
* "open_time" controls how long the door's animation lasts.
* "power_consumption" controls the door's power consumption when closed.
* "sound" sets the sound the door makes.

## Toggler

The "Toggler" entity toggles its output circuit when its input circuit turns on.

* "in_circuit" sets the toggle's input circuit.
* "out_circuit" sets its output.

## Camera

The "Camera" entity places a camera which can be viewed by the player.

* "angle": The camera's facing angle.
* "camera_id": The ID of this camera.
* "circuit": The circuit this camera depends on, if any.
* "elevation": The camera's elevation angle.
* "fov": The camera's field of view, in degrees.
* "max_angle": The highest angle to which the camera can rotate, relative to its starting angle.
* "min_angle": The lowest angle to which the camera can rotate, relative to its starting angle.
* "name": The human-friendly name of this camera.
* "requires_circuit": Whether the camera requires a circuit to be viewed.
* "room": The room to which this camera corresponds.
* "rotates_manually": Whether the camera is manually rotated, as opposed to automatically.

## Map Segment

The "MapSegment" entity stores information about a room. Each MapSegment entity must be convex, but multiple entities may exist per room.

* "room": The ID of the room.
* "type": The type of space this segment represents. Can be 'room', 'vent', 'stair_ns', 'stair_we', 'door', or 'outdoors'.

## Momentary

The "Momentary" entity will activate and immediately deactivate a circuit when its input circuit turns on.

* "in_circuit"
* "out_circuit"

## Particle
TBD

## Generator
TBD

## Monitor
TBD

## Look Detector
TBD

## Piano
TBD

## Battery Pile
TBD