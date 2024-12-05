# Hand poses
A `Hand Pose` is a type of `Scriptable Object` that stores `FingerPose`s.

You can create a `Hand Pose` manually by right-clicking in your project view and selecting `Create` → `BIMOS` → `Hand Pose`

![image](https://github.com/user-attachments/assets/106c0fdc-2e71-40a8-aa3e-e99d6ee1f668)

Hand poses have sub-poses that are laid out like so:
- Thumb
  - Idle
  - Thumbrest Touched
  - Primary Touched
  - Primary Button
  - Secondary Touched
  - Secondary Button
  - Thumbstick Touched
- Index
  - Open
  - Closed
  - Trigger Touched
- Middle
  - Open
  - Closed
- Ring
  - Open
  - Closed
- Little
  - Open
  - Closed

These sub-poses can be edited and allow the fingers to move around depending on button inputs.

# Hand pose editor

The `Hand Pose Editor` is a tool that allows for the creation of `Hand Pose`s:

To open the `Hand Pose Editor`, select `Window` → `BIMOS` → `Hand Pose Editor`.

![image](https://github.com/user-attachments/assets/6615f5cc-5190-4d57-9dd4-e84aa4db09a6)

The `Hand Pose Editor` has buttons to aid in the creation of `Hand Pose`s:

![image](https://github.com/user-attachments/assets/d147c074-8206-4b96-8d52-75c2203e0da9)

- Select
  - If a `Snap Grab`, `Offhand Grab` or `Line Grab` is selected in the `Hierarchy`, spawns a `Dummy Hand` at the transform of the `Grab`
  - Otherwise, spawns the `Dummy Hand` in front of the scene camera
  - The `Dummy Hand` is destroyed when the `Hand Pose Editor` is closed

## File Handling

- New
  - Resets the `Dummy Hand` and creates a new `Hand Pose` to edit
- Open
  - Opens `File Explorer` for selecting a `Hand Pose` from `Assets`
- Save
  - If a `Hand Pose` file is currently open, saves the current `Hand Pose` to the file
  - Otherwise, see `Save as`
- Save as
  - Opens `File Explorer` for selecting a location and name to save the current `Hand Pose` to a file

## Misc

- Swap to left/right hand
  - Swaps the `Dummy Hand` to be the left/right hand
  - Does NOT change the selected `Grab`'s `Is Left Handed` or `Is Right Handed` values
- Spawn mirror/Mirror grabs
  - Spawns a `Mirror` object that goes through the centre of the selected `Grab`'s parent
  - You can rotate and move the `Mirror` to change the mirror plane that will be applied to the `Grab`s
  - Only `Grab`s selected in the `Hierarchy` will be mirrored when `Mirror grabs` is selected
    - If these grabs have "Left" or "Right" in their names, they will be swapped to the opposite direction
  - The `Mirror` is destroyed when the `Hand Pose Editor` is closed

## Sub-poses

The following sub-pose buttons only affect the fingers underneath them. Any changes to other fingers will not be written to the `Hand Pose`.

- Open
  - Thumb
  - Index
  - Middle
  - Ring
  - Little
- Closed
  - Index
  - Middle
  - Ring
  - Little
- Trigger touched
  - Index
- Thumbrest touched
  - Thumb
- Thumbstick touched
  - Thumb
- Primary touched
  - Thumb
- Primary button
  - Thumb
- Secondary touched
  - Thumb
- Secondary button
  - Thumb

The `Hand Pose Editor` has no support for copying sub-poses to other sub-poses, so you'll have to copy and paste the data manually:

1. Find your `Hand Pose` in the `Project` window

![image](https://github.com/user-attachments/assets/7dd7a762-2632-4adb-8a41-640418a8f6c1)

2. In the `Inspector`, right-click the sub-pose you wish to copy and select `Copy`
3. Right-click the sub-pose you wish to paste into and select `Paste`

![image](https://github.com/user-attachments/assets/b8a05805-c56d-45d8-b1bb-4b647be7f437) ![image](https://github.com/user-attachments/assets/bd009295-aa26-4a22-a752-6d101ddc07b4)