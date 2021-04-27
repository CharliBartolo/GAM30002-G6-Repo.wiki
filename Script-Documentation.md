# Script Documentation
## InteractableBase
The base class for any and all interactable objects. Provides abstract functionality for player-object interactions via the Interact key (currently E).
### Variables
None, it's an abstract class.

### Functions
* InteractionType pInteractionType - Property that returns the InteractionType of the object using this script. Can be either Carry, RotateOnly, or Use. Carry is used by objects that can be picked up, moved, and thrown around in front of the character (i.e. Amnesia, Half Life 2). RotateOnly is used by objects that are aimable, such as Spotlights. Use is used by objects that only require a single interaction event, such as button pushes, item using etc.
* PlayerFPControls pPlayerFPControls - Property that returns the PlayerFPControls script passed in by OnInteractEnter. Only used when object requires constant interaction / input beyond a single button press, but otherwise accesses all player's inputs as required.
* void OnInteractEnter - Runs on the first frame the player interacts with the object. Takes the players input script as a reference to be stored, if required.
* void OnInteracting - Runs every frame the player is still interacting with the object. Right now, this is determined by a held Interact input (e.g. holding E to rotate a spotlight)
* void OnInteractExit - Runs on the last frame the player interacts with the object.

## TemperatureStateBase.cs
The script responsible for temperature calculations and determining which behaviour other objects should perform based on temperature. Most objects with temperature dependent behaviours inherit from this script.
### Variables
* Enum Tempstate - Has three possible states (Hot, Cold and Neutral).
* Enum TempStatesAllowed - Has 4 possible states (HotAndCold, OnlyHot, OnlyCold and Only Neutral) which are used to restrict state changes.
* bool debugEnabled - If enabled, prints debug lines to console.
* TempState currentTempState - Shows the current state the object is in. If currentTemp has hit tempMax, object will be Hot. If it returns to zero, object will be Neutral.
* TempStatesAllowed allowedTempStates - The active restriction of temperature states on the object. If OnlyHot, object can be Hot and Neutral.
* float currentTemp - Shows the current temperature of the object, and will change the object's state based on this value.
* float powerDownRateInSeconds - How long it takes (in seconds) to power down from a state (Hot/Cold to Neutral) without outside intervention.
* bool isPermanentlyPowered - Determines if the object should power down over time at all. As is, it still allows outside objects to change its temperature.
* float tempMin - The minimum possible value for temperature, at which point the object will become Cold.
* float tempMax - The maximum possible value for temperature, at which point the object will become Hot.
* float tempNeutral- The neutral value for temperature, where the object will return to Neutral if it was Hot or Cold.
### Functions
* void Update - A Unity-specific function that runs every frame. Runs TemperatureClamp() to keep currentTemp in range, then determines which TempState the object should be in based on current temperature. Then checks if it should power down over time, and finally runs PerformTemperatureBehaviour, passing the currentTempState as the value.
* void TemperatureClamp - Clamps currentTemp so that it can only ever be a value between tempMin and tempMax, and is corrected if it goes out of bounds.
* void PowerDownToNeutral - Slowly returns currentTemp to tempNeutral if it is ever above or below that value. Rate of change is affected by variable powerDownRateInSeconds.
* void ChangeTemperature - Adds whatever value is passed as a parameter to currentTemp, then runs TemperatureClamp to keep the value in bounds.
* void SetTemperature - Sets currentTemp to the parameter value, then runs TemperatureClamp to keep the value in bounds.

## CrystalBehaviour.cs
## PlayerController.cs
### Variables
* enum PlayerState
* PlayerState playerControlState
* bool _useRigidBody
* List<string> playerInventory
* RayCastShootComplete raygunScript
* PlayerFPControls controls
* float movementSpeed
* float interactRange
* bool isGravityEnabled
* bool isGunEnabled
* bool isGrounded
* Vector3 playerVelocity
* Camera playerCam
* Vector2 mouseSensitivity
* Vector2 mouseSmoothing
* Vector2 _mouseAbsolute
* Vector2 _mouseSmooth
* Rigidbody playerRB
* Transform groundChecker
* InteractableBase currentInteractingObject
### Functions