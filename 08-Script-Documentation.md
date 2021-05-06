# InteractableBase.cs
The base class for any and all interactable objects. Provides abstract functionality for player-object interactions via the Interact key (currently E).
## Variables
None, it's an abstract class.
## Functions
* InteractionType pInteractionType - Property that returns the InteractionType of the object using this script. Can be either Carry, RotateOnly, or Use. Carry is used by objects that can be picked up, moved, and thrown around in front of the character (i.e. Amnesia, Half Life 2). RotateOnly is used by objects that are aimable, such as Spotlights. Use is used by objects that only require a single interaction event, such as button pushes, item using etc.
* PlayerFPControls pPlayerFPControls - Property that returns the PlayerFPControls script passed in by OnInteractEnter. Only used when object requires constant interaction / input beyond a single button press, but otherwise accesses all player's inputs as required.
* void OnInteractEnter - Runs on the first frame the player interacts with the object. Takes the players input script as a reference to be stored, if required.
* void OnInteracting - Runs every frame the player is still interacting with the object. Right now, this is determined by a held Interact input (e.g. holding E to rotate a spotlight)
* void OnInteractExit - Runs on the last frame the player interacts with the object.

# CollectInteractable.cs
Inherits from InteractableBase.cs
## Variables
* string itemName - The name of the item, which will be entered into the player's inventory upon interaction
* InteractionType interactionType - The type of interaction this object will implement, in this case Use
* PlayerFPControls playerControls - Reference to the player's InputActions object.
## Functions
* OnInteractExit - As is, just Destroys the gameObject after interaction is complete.
* InteractionType pInteractionType - Get-and-Set property that uses interactionType.
* PlayerFPControls pPlayerFPControls - Get-and-Set property that uses playerControls.

# DeathEffect.cs
The script responsible for the death vignette upon being frozen over / overheated.
## Variables
* Image Fade - The image to gradually overlay on the screen upon death.
* TemperatureStateBase crntTemp - The player's current temp state, to see if the player's died.
## Functions
* void Start - Sets the image alpha to zero so the vignette is not visible for the player until death.
* void Update - Runs DeathFade every frame to check if the player has died.
* void DeathFade - Checks the player's temperature state. If the player is overheating or freezing, fade in the vignette and change the colour of it as appropriate (white-blue for freeze, orage-red for overheat).

# ITemperature.cs
An interface that lays out all required functionality for any object that has temperature dependent behaviour.
## Variables
* enum Tempstate - Has three possible states (Hot, Cold and Neutral).
* enum TempStatesAllowed - Has 4 possible states (HotAndCold, OnlyHot, OnlyCold and Only Neutral) which are used to restrict state changes.
## Functions
As this is an interface, these functions do nothing on their own. However, we will outline what is the expected functionality of objects that implement this interface
* void PerformTemperatureBehaviour - Objects should perform their temperature-dependent behaviour based on their current temperature value or temperature state.
* void TemperatureClamp - Objects should clamp their temperature values so that they remain within their hot and cold bounds.
* void ChangeTemperature - Objects use this to change their temperature value by the passed-in amount (i.e. ChangeTemperature(15f) would add 15 to the current Temperature.)
* void SetTemperature - Objects use this to set their temperature to the passed-in amount (i.e. SetTemperature(-50f) would set Current Temperature to -50f, regardless of its current value.)
* void PowerDownToNeutral - This is used to have an object's temperature return to it's neutral state over time. The value to pass in the parameter is used to determine if the temperature needs to either increment or decrement to return to neutral (i.e use tempMax if current temperature is positive, use tempMin if current temperature is negative)
* float CurrentTemperature - A getter property for outside objects to access the implementing object's current temperature value.
* tempState CurrentTempState - A getter and setter property for outside objects to access and write to the implementing object's temperature state.
* tempStatesAllowed TempStatesAllowed - A getter and setter property for outside objects to access and write to the implementing object's allowed temperature states.
* float[] TempValueRange - A getter and setter property used for storing the implementing object's temperature values for the tempMin, tempNeutral, and tempMax values. Can be accessed and written to by outside objects via this property.

# TemperatureStateBase.cs
The script responsible for temperature calculations and determining which behaviour other objects should perform based on temperature. Most objects with temperature dependent behaviours inherit from this script. Implements ITemperature interface.
## Variables
* bool debugEnabled - If enabled, prints debug lines to console.
* TempState currentTempState - Shows the current state the object is in. If currentTemp has hit tempMax, object will be Hot. If it returns to zero, object will be Neutral.
* TempStatesAllowed allowedTempStates - The active restriction of temperature states on the object. If OnlyHot, object can be Hot and Neutral.
* float currentTemp - Shows the current temperature of the object, and will change the object's state based on this value.
* float powerDownRateInSeconds - How long it takes (in seconds) to power down from a state (Hot/Cold to Neutral) without outside intervention.
* bool isPermanentlyPowered - Determines if the object should power down over time at all. As is, it still allows outside objects to change its temperature.
* float tempMin - The minimum possible value for temperature, at which point the object will become Cold.
* float tempMax - The maximum possible value for temperature, at which point the object will become Hot.
* float tempNeutral- The neutral value for temperature, where the object will return to Neutral if it was Hot or Cold.
## Functions
* void Update - A Unity-specific function that runs every frame. Runs TemperatureClamp() to keep currentTemp in range, then determines which TempState the object should be in based on current temperature. Then checks if it should power down over time, and finally runs PerformTemperatureBehaviour, passing the currentTempState as the value.
* void TemperatureClamp - Clamps currentTemp so that it can only ever be a value between tempMin and tempMax, and is corrected if it goes out of bounds.
* void PowerDownToNeutral - Slowly returns currentTemp to tempNeutral if it is ever above or below that value. Rate of change is affected by variable powerDownRateInSeconds.
* void ChangeTemperature - Adds whatever value is passed as a parameter to currentTemp, then runs TemperatureClamp to keep the value in bounds.
* void SetTemperature - Sets currentTemp to the parameter value, then runs TemperatureClamp to keep the value in bounds.

# CrystalBehaviour.cs
## Variables
* Collider crystalTemperatureArea - Used as a trigger area, defining the boundary of temperature effects. Entering the boundary means being afflicted by heat + low gravity, or cold + slippery surface.
* Physicmaterial icyPhysicMaterial - The PhysicMaterial to apply to objects when the crystal is cold and they're within its bounds.
* Light areaLight - The light used for volumetric lighting, giving a visual representation to the AoE boundary.
* List<GameObject> objectsInTempArea - A list of all objects currently considered in the AoE boundary.
* float temperatureValueToEmit - The Hot / Cold value to apply to objects every frame when the crystal is powered up and objects are in range.
* bool canBePowered- Determines if the crystal is capable of being powered on. True = can be powered up, false = unable to be powered up, remains in neutral. 
## Functions
* void PerformTemperatureBehaviour - Determines effect to apply to objects in area based on current state. If it canBePowered, performs a different behaviour based on current TempState. If hot or cold, ApplyTemperatureToOtherObjects. If hot, SpreadLowGravToArea, and if cold, SpreadIceToArea.
* void OnTriggerEnter - Runs when an object enters the Temperature Area. If the object hasn't already been entered into the list of game objects in the affectable area, add it.
* void OnTriggerExit - Runs when an object exits the Temperature Area. Remove the object from the list of game objects in the affectable area.
* void ApplyTemperatureToOtherObjects - Applies the temperatureValueToEmit on all objects within range, so long as they are capable of being affected by temperature.
* void SpreadLowGravToArea - Applies a constant upward force to physics objects in the area.
* void SpreadIceToArea - Applies a slippery physic material to physics objects in the area.


# PlayerController.cs ***Needs updating***
Responsible for player controls and inputs, including raygun controls, movement, camera controls and interactions.
## Variables
* enum PlayerState - Used to determine Player's Control State. Possible values are ControlsDisabled (No movement or input possible), MoveAndLook (full controls), and MoveOnly (Player can move but cannot turn the camera).
* PlayerState playerControlState - Uses the above enum to store the player's current state.
* List<string> playerInventory - Contains a list of "objects" the player contains and can use contextually when interacting with certain objects. For example, the player must hold a "Raygun" in order for it to be visible and fired.
* RayCastShootComplete raygunScript - Script reference attached to the raygun object. Mainly used for changing gun visibility and binding controls to player input.
* PlayerFPControls controls - A reference to the InputActions object that holds all the player's possible actions, and potential button bindings for each action.
* float movementSpeed - Simple value that dictates how much force the player moves with.
* float interactRange - The range that the player can perform interactions from.
* bool isGunEnabled - Indicates if the gun is equipped and usable. True = held and usable, false = unequipped and unusable.
* bool isGrounded - Indicates if the player is on the ground or not. True = on the ground, false = airborne.
* Camera playerCam - Holds a reference to the player camera object.
* Vector2 mouseSensitivity - How sensitive the mouse input should be. X - horizontal, Y - vertical, higher values = more sensitive.
* Vector2 mouseSmoothing - How smoothed out should the input be. Same as mouseSensitivity, X and Y for horizontal and vertical, higher values = more smoothed out.
* Vector2 _mouseAbsolute - Dictates the current camera orientation.
* Vector2 _mouseSmooth - Dicates how far the camera will turn in the next frame.
* Rigidbody playerRB - A reference to the player's rigidbody component. Used for movement, and all physics interactions.
* Transform groundChecker - The transform to aim a spherecast at for checking if the player is on the ground.
* InteractableBase currentInteractingObject - A reference to the object the player is currently interacting with. 
## Functions
* void Awake - Unity function, runs on game start, initialises controls, and locks the cursor to the window
* void Update - Runs every frame, checks the player state and adjusts controls accordingly.
* void MovePlayer - Adds force to the player in the direction given. By default, direction is indicated by player's movement keys, in our case WASD and the left analog stick.
* void Jump - Checks if the player's grounded. If they are, add an upward force.
* void SetShootingEnabled - Used to set gun's state. True = gun is held and usable, false = gun is hidden and unusable.
* void Interact - Used for player - object interactions. Starts with a raycast from the camera position in the direction the camera is facing. If it hits an object considered Interactable, that object is added to the player's current interacting object. From there, the scripted interaction on the object is run, and player control scheme is changed based on the type of interactable.
* void ExitInteract - Runs on the last frame of player - object interaction. If there is an object currently being interacted with, re-enable controls if the object interaction required a change in controls, run the object's OnInteractExit(), and set currentInteractingObject to null to prevent further interaction.
* Vector2 MouseSmooth - Responsible for mouse input smoothing. Take the mouse delta (the change in mouse position since the last frame), scale based on mouseSensitivity and mouseSmoothing variables, and Lerp mouse movement over time with the mouse delta. Returns_mouseSmooth.
* void ResetMouse - Removes saved movement from smoothing that would apply to mouse looking.
* void MouseClamp - Clamps the possible camera orientations (controlled by the mouse) so that it cannot exceed those limits.
* void MouseLook - Responsible for looking around with the mouse. Sets _mouseAbsolute based on MouseSmooth(), clamps the mouse values, then orients the character and camera based on the result.
* void GroundedCheck - Checks if the player is grounded, and sets isGrounded based on the result. Performs CheckSphere() at the groundChecker position (by default positioned at the player's feet) to determine if a physics object is close enough to be considered grounded.
* void LockCursor - Locks the cursor to the game window and hides it.
* void UnlockCursor - Unlocks the cursor and makes it visible.
* void OnGUI - Used for debugging purposes right now, lists the player inventory in the top left of the screen.

# PlayerTemperature.cs
Responsible for player-related temperature dependent behaviour, primarily returning to neutral, and updating the PlayerUI slider value with the current temperature
## Variables
* float _valueChangeSpeed - Debug variable, used to test increment / decrement of temperature
* float powerDownRateInSeconds- Inherited from TemperatureStateBase, default value of 15f means the player's temperature will return to neutral in a maximum of 15 seconds, assuming no outside temperature influence. 
## Functions
* void ValueChange - Sets the value of the slider passed in to the current temperature.

# PlayerUI.cs
Responsible for the UI, particularly the slider that indicates how close the player is to being overwhelmed by heat / cold.
## Variables
* Slider _sliderTemp  - The player's temperature gauge, as a Unity slider.
* PlayerTemperature _playerTemp - Reference to the script that handles player's temperature
* string _temp - Debug string, used to test UI updating based on area.
## Functions
* void Update - Used to update the slider's value based on the current temperature in _playerTemp
* LocationCheck - Debug function used to test hot / cold area, and value updating accordingly.

# RayCastShootComplete.cs
Responsible for the Raygun's behaviour, including firing, swapping beams, and each beam's effect on the environment.
## Variables
* float tempChange - The temperature value that the raygun adds / subtracts from whatever it hits.
* float weaponRange - The maximum range of the raygun's beam.
* float hitForce - The force to apply to objects hit by the raygun beam.
* Transform gunEnd - Stores a reference to an empty object placed at the end of the raygun. Used for determining beam starting position.
* Camera fpsCam - A reference to the player's camera.
* GameObject spherecollider - Unused for the moment, would apply an area of effect for temperature at the hit position.
* GameObject particleAtEnd_ice - Stores reference to particle emitter at end of gun. Enabled when gun is firing and in cold mode.
* GameObject particleAtEnd_fire - Stores reference to particle emitter at end of gun. Enabled when gun is firing and in hot mode.
* bool triggerHeld - Used to determine if the player is currently firing. True = Gun firing, False = gun is not firing.
* LineRenderer laserLine - A reference to the LineRenderer object that gives us a visible ray when firing.
* Material hotMaterial - The material to apply to the LineRenderer when the gun is in hot mode and firing.
* Material coldMaterial - The material to apply to the LineRenderer when the gun is in cold mode and firing.
* bool cold - Used to determine the current mode of the gun. True = Gun is in cold mode, False = Gun is in hot mode.
## Functions
* void Start - Unity default function, runs at game start. Gets components for laserLine and fpsCam from attached object.
* void SwapBeam - Toggles the cold bool when the SwapBeam input is received from the player's inputs.
* void FireBeam - Sets triggerHeld to true when Fire input is received, and sets triggerHeld to false if the Fire input is released.
* void LateUpdate - Enables the raygun's beam, renderer, and behaviour code when triggerHeld is true. Otherwise, these are all disabled.