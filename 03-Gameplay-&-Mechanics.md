# Gameplay

### Temperature States
Players use a temperature manipulating beam gun that fires in two modes, freezing blue beam and a superhot red beam. Objects in the open level spaces will interact with the beam gun in one of four ways.

 - They can only be heated up.
 - They can only be cooled down.
 - They can be heated up AND cooled down.
 - They cannot be heated OR cooled down.

Level spaces will be rather large and open, with puzzles blocking players from reaching the exit of each level. Manipulating the environment with the beam gun will allow players to freely choose how to approach the puzzle with their own solution.

# Mechanics
The list of mechanics below are in a state of progress. For the purposes of listing all mechanics that can be reviewed, all currently designed mechanics are listed. They are all subject to change and will be short listed towards the Alpha build release.
Mechanics are listed with a prefix number to ensure that Trello cards can be accurately linked back to the GDD for consistency and ease of accessibility for information. Example: Mechanic 01: Beamgun.

### 1. Beamgun
Beam gun that has two modes:
 - Blue Beam: Fire cold blue laser beam that triggers COLD effect.
 - Red Beam: Fire hot red laser beam that triggers HEAT effect.

Beams apply decals to unscripted environments, otherwise apply relevant effects

### 2. Beamgun Reticle
Beam gun reticle has a marker that slides along the terrain to allow players to know where the beam will go at all times.
Image. Cold reticle is a diamond shape, heat reticle is a circle shape.

![](https://i.imgur.com/NXlHuiH.jpg)

Image. From the perspective of the player, yellow markers range in size depending on the target location the reticle is aimed at. (Source. Destiny 2. Bungie. This image will be replaced with a game image at a later point)

![](https://i.imgur.com/BHlQTAr.jpg)

### 3. Temperature Shader System
Particle system that grows over each object surface when fired.
 - Blue beam: Small icy crystals grow over the normal surfaces of an object.
 - Red beam: Ember particle effect emanates over the object.

### 4. Light Crystals
Inanimate grey crystals that come in two forms
 - Small floating crystals that the player can pick up and place into a different location. These crystals are slotted into the gun for storage (just one at a time).
 - Larger crystals floating on the ceiling or stuck in the cavern walls.

The larger crystals can be activated into two states by firing the Beam Gun at them. Once a crystal has been activated, its effect lasts for 30 seconds until turning back into the grey crystal form.
 - Red Beam: Makes the crystal generate a red hue, lighting the area up in a deep red.
 - Blue Beam: Makes the crystal generate a blue hue, lighting the area up in a deep blue.
The smaller crystals can be slot into special lamps that shine a small spotlight onto a target area that the player controls. The colours of light will be a softer colour opposed to their larger crystal cousins. Likewise, they can be activated by shooting the Beam Gun at them and last for 30 seconds.

Both crystals sizes have two light effects that have their own mechanical effect onto the terrain surface and specific structure surfaces.
 - Red Light: Creates cracks in the ground that generate a thermal updraft, lifting every object that has a physics tag associated with it up into the air. The player gains a low-gravity jump when under the influence of the red light.
 - Blue Light: Creates a non-friction surface onto the ground that allows every object and player that has a physics tag associated with it to slide smoothly along the surfaces.

### 5. Temperature Health Gauge
Temperature bar that guides the player's health.
 - Heat Bar: Right Bar. Fills up in a gradient when under the influence of the heat.
 - Cold Bar: Left Bar. Fills up in a gradient when under the influence of the cold.
 - Temperature Status: When the player is under the influence of Heat or Cold, the temperature gauge fills with the respective element, gradually filling until it lights up strongly indicating that the player must immediate vacate from the location that they are in to cool down or heat back up (from cold or heat states respectively).

If the player does not leave in time, their screen immediately fades to black and the character dies from frostbite or heatstroke.

Image Example. Current Temperature Status 70% full under the influence of the Heat. Once the meter fills to 100%, the player will experience quick vignette flashes to indicate that they are dying, before succumbing to the temperature.

![](https://i.imgur.com/gb9wvmW.jpg)

### 6. Pressure Pads
Pressure pads using weight activation to activate other elements (e.g. gate open).

### 7. Surface Vents
Surface vents that create an updraft when affected by Red Beam and deactivate when affected by Blue Beam.

### 8. Water System
Water stream that can be interacted directly with the Blue Beam.
 - When fired at the water, large chunks of ice form at the surface, allowing the players to stand on them to traverse the stream.
 - These chunks of ice can be fired upon by the Red Beam, slowly melting them back into the stream.

### 9. Snowballs
Snowballs and other boulder-like objects that can be built up to size with the Blue Beam and decreased in size with the Red Beam.

### 10. Ice Building
Ice structures that can be built using the Blue Beam to create an ice terrain for purposes of reaching previously unreachable locations.

### 11. Burning Through Objects
Burn holes using the Red Beam in marked areas, and seal them up with the Blue Beam.

### 12. Interacting with Objects
Some interactables (e.g computer controls) start off in the cold state and need to be heated up with the Red Beam in order to operate.

### 13. Position Locking
Some interactables need to be frozen cold with the Blue Beam to pause their spatial position.

### 14. Beamgun Barrel Indicator
Visual effect on weapon’s barrel to indicate what mode is currently selected for the Beam Gun.

https://i.gyazo.com/7c2694dfd592ba4fb35c15275b1ad144.mp4

Image and video. Final VFX of the cold and heat versions of weapon VFX.

https://i.gyazo.com/854d24b8d2c83f99fd03bf7a2a3ea440.mp4

Image. Example of the cold visual effect and beamgun firing the cold beam.

### 15. Hot Springs
Hot springs that have steaming hot water, using the Cold beam does nothing initially. You need to illuminate the space with Cold crystals to reduce the temperature, to then use the Cold beam to create ice platforms.

### 16. Doors
Door that is locked in the first room. It has a machine in front of it that acts as the unlock-door machine.
Shooting the machine for 1 seconds makes the door open with the effects:
 - Blue beam: The door slides to the right to a certain distance. The door will quickly slide back to its resting point once the player stops shooting the machine.
 - Red beam: The door slides upwards to a certain distance. The door will quickly slide back down to its resting point once the player stops shooting the machine

The player needs to shoot the door with the opposite colour beam that they used to activate the door, for the door to stick to its current position.
 - Example: The player shoots the machine with the red beam, raising the door. Before the door can slide back to its resting position, the player quickly shoots the door with the blue beam and freezes the position of the door. The player then continues to the next room.

### 17. Floating Rocks
Floating rocks and other objects that float to a maximum height determined by their mass, when under the influence of red crystal light.

### 18. Floating platforms
Floating platforms that are associated with an alien machine powered by a crystal.
 - Cold powered platforms move on the horizontal plane.
 - Heat powered platforms move on the vertical plane.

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
