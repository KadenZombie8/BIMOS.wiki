# Grabs
- Sets the hand to use the `Hand Pose` hand pose when grabbed
- Set what hand(s) can grab using `Is Left Handed` and `Is Right Handed`
- Enable/disable other grabs when grabbed using `Enable Grabs` and `Disable Grabs`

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

# Creating hand poses
1. Select `Window/BIMOS/Hand Pose Editor`

![image](https://github.com/user-attachments/assets/6615f5cc-5190-4d57-9dd4-e84aa4db09a6)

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