# Creating a new project

Create a new `Universal 3D` project
   - Skip this step if you already have a project

![1](https://github.com/user-attachments/assets/0dea7c1d-a81b-4803-bcab-912b637e89f5)

# Adding the package
## By release package
1. Select the latest `Release` under `Releases` on the [GitHub repository](https://github.com/KadenZombie8/BIMOS).

![image](https://github.com/user-attachments/assets/a80988e7-0e1f-47fb-81ce-552c145ebb05)

2. Select and download `BIMOS.unitypackage`

![image](https://github.com/user-attachments/assets/01532d6d-4779-4e87-8c3a-cf9b928d410c)

3. Drag `BIMOS.unitypackage` into the `Project` window

## By Git URL (not recommended)
1. Select `Window` → `Package Manager`

![2](https://github.com/user-attachments/assets/d1e0acfb-b853-42f8-bceb-5373d9c484bc)

2. Select `Install package from git URL...`

![3](https://github.com/user-attachments/assets/15287444-5fce-46ef-8b70-03b43585e5c5)

3. Copy and paste in `https://github.com/KadenZombie8/BIMOS.git`

![4](https://github.com/user-attachments/assets/58eeec6d-0c82-455f-b08f-fccb47c808d0)

# Configuring OpenXR

1. Select `Edit` → `Project Settings...`

![5](https://github.com/user-attachments/assets/333ffd25-2da6-48f3-b1ba-02c526d33c0a)

2. Select `XR Plug-in Management`

![6](https://github.com/user-attachments/assets/680c2a37-eedb-4696-a4cf-f6657a789f92)

3. Enable `OpenXR` under `Plug-in Providers` for PC

![7](https://github.com/user-attachments/assets/3448d58f-d12f-4345-b14f-a98056c9d500)

4. Enable `OpenXR` under `Plug-in Providers` for Android

![8](https://github.com/user-attachments/assets/94eed815-4374-4f58-a6e5-a3f161afa0d2)

5. Select `Project Validation` under `XR Plug-in Management`

![9](https://github.com/user-attachments/assets/fbba9d3a-ed6c-4340-ac55-bf55437762a0)

6. Select `Fix All` under `Validation Rules`

![10](https://github.com/user-attachments/assets/963a61c7-49e7-4d3a-aa77-3d22e94a4ccd)

7. Select `OpenXR` under `XR Plug-in Management`

![11](https://github.com/user-attachments/assets/960f908c-379d-4c98-8d1a-32534ad1c846)

8. Select the following under `Enabled Interaction Profiles` for PC:
    - `HTC Vive Controller Profile`
    - `Oculus Touch Controller Profile`
    - `HP Reverb G2 Controller Profile`
    - `Valve Index Controller Profile`

![image](https://github.com/user-attachments/assets/ae186f2d-b10c-41ce-824f-6a588caa85c2)

9. Select `Oculus Touch Controller Profile` under `Enabled Interaction Profiles` for Android

![13](https://github.com/user-attachments/assets/0371c38f-ea60-4b43-84a3-2cf32c9a95a5)

10. Select `Meta Quest Support` under `OpenXR Feature Groups` for Android

![14](https://github.com/user-attachments/assets/f060e659-841e-4245-beff-d29f8cafe85d)

# Configuring WebXR ([skip](https://github.com/KadenZombie8/BIMOS/wiki/1-%E2%80%90-Installing-BIMOS#configuring-project-settings) if you don't have WebXR installed)

1. Install WebXR using their [instructions](https://github.com/De-Panther/unity-webxr-export/blob/master/Packages/webxr/README.md).
2. Select the `[BIMOS] Player Rig` `Prefab` in `BIMOS/Assets`

![image](https://github.com/user-attachments/assets/8bed3f74-fb11-46e8-a3fc-60f5d5fb2203)

3. Select the `LeftController` and `RightController` under `[BIMOS] Player Rig/ControllerRig/CameraOffset/FloorOffset`

![image](https://github.com/user-attachments/assets/cb1e8b5a-57e3-499c-9725-c573b7d7316e)

4. Add `Web XR Controller` components to `LeftController` and `RightController`
  - Set `Hand` to `LEFT` for the `LeftController` and `RIGHT` for the `RightController`
  - Tick `Always Use Grip` on both

![image](https://github.com/user-attachments/assets/14dcf746-c1fd-48cc-b2a1-3c782facdc61)

# Configuring project settings

1. Select `Tags and Layers`

![15](https://github.com/user-attachments/assets/d4ca205b-4a3c-4cf8-880a-04523bbf5679)

2. Add `BIMOSRig` and `BIMOSMenu` under `Layers`
    - The layer number does not matter
    - The layers must not already be in use by any game objects

![16](https://github.com/user-attachments/assets/54729c3b-39a7-401e-bd02-2a898d4bd60a)

3. Select `Assets/Settings` under `Project`

![17](https://github.com/user-attachments/assets/7ce1e313-d0a8-46ab-8a5b-30762c5e7611)

4. Enable the `Decal` render feature in both `PC_Renderer` and `Mobile_Renderer` by selecting `Add Render Feature`
    - You may want to remove the `Screen Space Ambient Occlusion` render feature from `PC_Renderer` for better performance

![18](https://github.com/user-attachments/assets/3d662537-0452-4edb-9352-c4adc127ccb1)
![19](https://github.com/user-attachments/assets/c759858e-2713-4979-9bff-c746f77d6225)

# Creating a new BIMOS scene
1. Select `File` → `New Scene`

![21](https://github.com/user-attachments/assets/20222fd6-7153-4e3a-a969-3d849a78662c)

2. Select `Standard (BIMOS)`

![22](https://github.com/user-attachments/assets/28d22d64-47dd-44f4-a813-20f76bbc73ea)

# Adding BIMOS to an existing scene

In `Hierarchy`, select `+` → `BIMOS` → `Spawn Point`
  - Make sure to remove all cameras from the scene beforehand

![23](https://github.com/user-attachments/assets/749f6559-90ac-4b21-b532-a0b090ce0d3f)

Now that you have BIMOS installed, you may want to [import some assets from the demo](https://github.com/KadenZombie8/BIMOS/wiki/2-%E2%80%90-Importing-demo-assets)!