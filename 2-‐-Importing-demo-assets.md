BIMOS contains sample assets and the sample scene from the demo that may be useful for level creation and programming:
- Axe
- BallCrate
- BlockTower
- Door
- Elevator
- GrappleGun
- Hammer
- Hook
- Key
- Ladder
- LargeSled
- PedestalButton
- Pistol
- Ragdoll
- Table
- Target
- Thruster
- ThrusterReversed
- Tower

# Importing demo assets

## By release package

1. Select the latest `Release` under `Releases` on the [GitHub repository](https://github.com/KadenZombie8/BIMOS).

![image](https://github.com/user-attachments/assets/848d6246-5561-49f1-b476-fed5d64aff9e)

2. Select and download `DemoAssets.unitypackage`

![image](https://github.com/user-attachments/assets/4aec7b32-994d-4651-b445-aba488eb9993)

3. Drag `Demo.unitypackage` into the `Project` window

The assets used in the demo will now be available in `Assets/Samples/BIMOS/1.x.x/Demo Assets`

## By Git URL

![image](https://github.com/user-attachments/assets/686d679c-2b5c-45fa-a6b4-781072597895)

The assets used in the demo will now be available in `Assets/Samples/BIMOS/1.x.x/Demo Assets`

## IMPORTANT NOTE

The `Sample` `Scene`'s triggers only work if `User Layer 6` is `BIMOSRig`:

![image](https://github.com/user-attachments/assets/d9cffaf4-93f8-465f-9d9e-6b741fb35691)

The `Sample` `Scene`'s lighting uses `Adaptive Probe Volumes`. Make sure you have them enabled in the `URP Asset` settings:

![image](https://github.com/user-attachments/assets/da6868cc-0130-4ce8-bff4-794db9806473)

# Special prefabs
## PedestalButton
- Script to trigger events is [DistanceTrigger](https://github.com/KadenZombie8/BIMOS/wiki/2-‐-Importing-demo-assets#distancetrigger) in `PedestalButton/Button`.
- `Event`s under `OnActivate ()` will be fired when `Button` is first pressed.
- `Event`s under `OnDeactivate ()` will be fired when `Button` is first released.

# Scripts
The sample assets contain scripts that could be helpful for level design.
You can find these scripts under `Add Component` → `BIMOS`:

![image](https://github.com/user-attachments/assets/fe25d193-02b4-4319-925b-1d09dc8bb941)

## TouchDetector
- Can be added to a `GameObject` with a `Collider` to detect when other `Collider`s of certain layers enter and exit it.
  - `Event`s added to `EnterEvent ()` will trigger when other colliders enter a collision with the collider.
  - `Event`s added to `ExitEvent ()` will trigger when other colliders exit a collision with the collider.
- The `Destroy On Touch` Boolean will destroy the `GameObject` with the script when another `Collider` enters a collision with it.
- The `Event`s will only be called if the other `Collider` uses a layer found in the `Layer Mask`.

## DistanceTrigger
- Used to detect when a transforms enters/exits a particular distance from another transform.
- Be careful with using many of these as the distance check happens every `FixedUpdate`.
- Used in the `Pistol` asset to determine where the slide is in relation to the rest of the gun.

## SceneManager
- Public procedures to change scene
  - Can be referenced by events
- `Quit()` quits the application
- `LoadScene(sceneIndex)` loads the scene at build index `sceneIndex`
- `LoadMainMenu()` loads the scene with the name `MainMenu`

## IDamageable
- Can be implemented into classes to make them able to be damaged by damaging items (currently only the pistol).
- Call `TakeDamage(damageAmount)` on a class that implements this interface to damage it.
- For an example, see `Target.cs` in the sample assets.

## Health
- Can be added to a `GameObject` with a `Collider` to store a health value which can be decreased through damage.
  - The only damaging item so far is the `Pistol`.
- The `Starting Health` is the health that the object will have when the game starts.
- `Events` added to `DeathEvent ()` will trigger when `Health` is less than or equal to 0.

## CollisionSounds
- Plays a random `AudioClip` from `Collision Clips` if a collision occurs with an `Impulse` greater than `Threshold Impulse`.
- The `Volume` of the `AudioSource` is constant as long as the `Threshold Impulse` is met.
- Used by the `Cartridge`s that are ejected from the `Pistol` asset.

## Respawner
- Respawns a Prefab in the scene when `Respawn()` is called.
- `Respawn On Awake` spawns the object when the scene loads.
- `Prefab` is the prefab to be respawned.
  - Used in the demo to respawn the `LargeSled`s in the `Slides` scene.