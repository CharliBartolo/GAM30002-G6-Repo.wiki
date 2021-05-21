# Gameplay

### Core Gameplay
Players use a matter-manipulating beam gun that fires in two modes, blue beam and a red beam. Objects in the open level spaces will interact with the blue beam, the red beam or both.
Level spaces will be large and open, with puzzles blocking players from reaching the exit of each level. Manipulating the environment with the beam gun will allow players to freely choose how to approach the puzzle with their own solution.

# Mechanics
Mechanics are listed with a prefix number to ensure that Trello cards can be accurately linked back to the GDD for consistency and ease of accessibility for information. Example: Mechanic 01: Beamgun.

### 1. Beamgun
Beam gun that has two modes:
 - Blue Beam: Fire blue laser beam that triggers HORIZONTAL effect.
 - Red Beam: Fire red laser beam that triggers VERTICAL effect.

Beams apply decals to unscripted environments, otherwise apply scripted effects.

### 2. Beamgun Reticle
Beam gun reticle has a marker that slides along the terrain to allow players to know where the beam will go at all times.

- Blue reticle is a diamond shape, heat reticle is a circle shape.
- Apply relevant UI effects for player affordance.

Image. The two shapes to indicate the active mode.

![](https://i.imgur.com/NXlHuiH.jpg)

Image. Reticle from the perspective of the player

![](https://i.imgur.com/XycZ7yK.jpg)

### 3. Particle System
Particle system that grows over each object surface when fired.
 - Blue beam: To be determined.
 - Red beam: To be determined.

### 4. Crystals
Inanimate crystals that come in two forms
 - Floating on the ceiling powered by a machine.
 - Inanimate crystals that are stuck in the cavern walls and can be manually altered to the opposite energy state.

The larger crystals can be activated into two states by firing the Beam Gun at them. Once a crystal has been activated, its effect lasts for a period of time until turning back into the inert state.

Crystals have two state effects that have their own mechanical effect onto the terrain surface and specific structure surfaces.
 - Red State: Produces an energy field that reduces gravity in an area around it.
 - Blue State: Affects the friction surface of the surrounding ground.

### 5. layer Radiation State bar
Radiation bar that guides the player's health.
 - Red Bar: Right Bar. Fills up in a gradient when under the influence of the red crystal radius.
 - Blue Bar: Left Bar. Fills up in a gradient when under the influence of the blue crystal radius.
 - Radiation Gauge: When the player is under the influence of Red or Blue, the gauge fills with the respective element, gradually filling until it lights up strongly indicating that the player must immediately vacate from the location to return to an innate state.
If the player does not leave in time, their screen immediately fades to black and the character dies from the state affects

Image Example. Current Radiation Status is innate. Once the meter fills to 100%, the player will experience quick vignette flashes to indicate that they are dying, before succumbing to the radiation.

![](https://i.imgur.com/gb9wvmW.jpg)

### 6. Pressure Pads
Pressure pads using weight activation to activate other elements (e.g. gate open).

### 7. Machinery
Machine switch interface that is activated by a blue/red beam. It controls machinery objects such as a moving platform. 

![](https://i.imgur.com/rWbJU7C.png)

### 8. Beamgun Barrel Indicator
Visual effect on weapon’s barrel to indicate what mode is currently selected for the Beam Gun.

https://i.gyazo.com/7c2694dfd592ba4fb35c15275b1ad144.mp4

Image and video. Final VFX of the cold and heat versions of weapon VFX.

https://i.gyazo.com/854d24b8d2c83f99fd03bf7a2a3ea440.mp4

Image. Example of the cold visual effect and beamgun firing the cold beam.

### 9. Doors
Door that is locked in the first room. It has a machine in front of it that acts as the unlock-door interface.
The machine has a simple 2-step key to open the door.
 - Shooting the machine with the blue beam slides the two door side-parts to the sides, as if a lock is released and they slide away effortlessly.
 - Shooting the machine with the red beam afterwards allows the door middle-part to rise upwards.
 - Shooting the door with the red beam first will not open the door. The middle-part can’t get past the geometry of the side-parts, an audio queue occurs to ensure that the player knows that what they did has not worked.

![](https://i.imgur.com/7g4skpt.jpg)

Image. Front view of the door with its three components, two that slide side-ways and one middle component that goes up.

### 10. Floating Rocks
Floating rocks and other objects that float to a maximum height determined by their mass, when under the influence of red light/beam.

### 11. Floating platforms
Floating platforms that are associated with an alien machine powered by a crystal.
 - Blue powered platforms move on the horizontal plane.
 - Red powered platforms move on the vertical plane.

![](https://i.imgur.com/rWbJU7C.png)

Image. Machine interface controlling the platforms.

# Game Options
### Graphics Settings
 - Screen Resolution
 - Texture Quality
 - Graphics Quality Presets
 - Fullscreen
 - Refresh Rate

### Sound Setting
 - Master Volume
 - Sound Effects

### Music
 - Controls
 - Custom Key Bindings
 - Controller Support (shows image of GamePad controller support)

# Player Behaviours to Avoid/Encourage

### Encouraged
 - Exploration.
 - Self-made puzzle solutions.
 - Satisfaction after beating puzzle checkpoints, or circumventing them altogether.

### Discouraged
 - Puzzles that are consistently bound to a single solution.
 - Lack of desire to explore mechanics and level.
 - Puzzle solutions that feel overly forced.
