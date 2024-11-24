# Grabs
- Sets the hand to use the `Hand Pose` hand pose when grabbed
- Set what hand(s) can grab using `Is Left Handed` and `Is Right Handed`
- Enable/disable other grabs when grabbed using `Enable Grabs` and `Disable Grabs`

# Grab types

## Auto grab
- Places hand onto nearest point of collider surface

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

![image](https://github.com/user-attachments/assets/d0caf5d3-456c-459f-b8c2-730d92ae82e9)

# Making interactables