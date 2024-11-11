# DamageOnHit

# DistanceTrigger
- `DistanceTrigger` is used to detect when a transforms enters/exits a particular distance from another transform.
- It is used in the `Pistol` asset to determine where the slide is in relation to the rest of the gun.
- Be careful with using many of these as the distance check happens every `FixedUpdate`.

# Health

# IDamageable

# IHittable

# IInteractable

# Respawner

# TouchDetector
- `TouchDetector` can be added to a `GameObject` with a `Collider` to detect when other `Collider`s of certain layers enter and exit it.
  - `Events` added to `EnterEvent ()` will trigger when other colliders enter a collision with the collider.
  - `Events` added to `ExitEvent ()` will trigger when other colliders exit a collision with the collider.
  - The `Destroy On Touch` Boolean will destroy the `GameObject` with the script when another `Collider` enters a collision with it.