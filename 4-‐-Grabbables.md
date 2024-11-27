# Grabs
- Sets the hand to use the `Hand Pose` hand pose when grabbed
- Set what hand(s) can grab using `Is Left Handed` and `Is Right Handed`
- Enable/disable other grabs when grabbed using `Enable Grabs` and `Disable Grabs`

You can make a `GameObject` into a grabbable by selecting `Add Component` → `BIMOS` → `Grabs` and selecting a grab type.

![image](https://github.com/user-attachments/assets/571aad7a-6f11-4bf4-91af-760f46a1e28b)

# Grab types

## Basic grab
- The hand doesn't move
- Best used for only prototyping
- Must be attached to a `GameObject` with a `Collider`

## Auto grab
- Places hand onto nearest point of collider surface
- Must be attached to a `GameObject` with a `Collider`

## Snap grab
- Snaps hand to specified pose

## Offhand grab
- Snaps hand to specified pose
- Gives full influence to other controller
- Useful for handguns

## Line grab
- Snaps hand to the nearest point on a line in specified direction
- Line is defined by a `Start` and `End` transform

# Interactables
- Allow the player to trigger events using controller inputs
  - Trigger
  - Primary button
  - Secondary button
- Events:
  - TriggerDownEvent
  - TriggerUpEvent
  - PrimaryDownEvent
  - PrimaryUpEvent
  - SecondaryDownEvent
  - SecondaryUpEvent
  - GrabEvent
  - ReleaseEvent
  - OnTick
    - Called every update while the attached `Grab` is held

# Hand pose editor
1. Select `Window` → `BIMOS` → `Hand Pose Editor`

![image](https://github.com/user-attachments/assets/6615f5cc-5190-4d57-9dd4-e84aa4db09a6)

![image](https://github.com/user-attachments/assets/d147c074-8206-4b96-8d52-75c2203e0da9)


2. 