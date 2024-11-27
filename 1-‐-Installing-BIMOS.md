# Creating a new project

1. Create a new `Universal 3D` project
   - Skip this step if you already have a project

![1](https://github.com/user-attachments/assets/0dea7c1d-a81b-4803-bcab-912b637e89f5)

# Adding the package
2. Select `Window` → `Package Manager`

![2](https://github.com/user-attachments/assets/d1e0acfb-b853-42f8-bceb-5373d9c484bc)

3. Select `Install package from git URL...`

![3](https://github.com/user-attachments/assets/15287444-5fce-46ef-8b70-03b43585e5c5)

4. Copy and paste in `https://github.com/KadenZombie8/BIMOS.git`

![4](https://github.com/user-attachments/assets/58eeec6d-0c82-455f-b08f-fccb47c808d0)

# Configuring OpenXR

5. Select `Edit` → `Project Settings...`

![5](https://github.com/user-attachments/assets/333ffd25-2da6-48f3-b1ba-02c526d33c0a)

6. Select `XR Plug-in Management`

![6](https://github.com/user-attachments/assets/680c2a37-eedb-4696-a4cf-f6657a789f92)

7. Enable `OpenXR` under `Plug-in Providers` for PC

![7](https://github.com/user-attachments/assets/3448d58f-d12f-4345-b14f-a98056c9d500)

8. Enable `OpenXR` under `Plug-in Providers` for Android

![8](https://github.com/user-attachments/assets/94eed815-4374-4f58-a6e5-a3f161afa0d2)

9. Select `Project Validation` under `XR Plug-in Management`

![9](https://github.com/user-attachments/assets/fbba9d3a-ed6c-4340-ac55-bf55437762a0)

10. Select `Fix All` under `Validation Rules`

![10](https://github.com/user-attachments/assets/963a61c7-49e7-4d3a-aa77-3d22e94a4ccd)

11. Select `OpenXR` under `XR Plug-in Management`

![11](https://github.com/user-attachments/assets/960f908c-379d-4c98-8d1a-32534ad1c846)

12. Select `Oculus Touch Controller Profile` under `Enabled Interaction Profiles` for PC
    - There's no need to add other profiles as OpenXR will remap user input to other controllers

![12](https://github.com/user-attachments/assets/447f1639-3e2a-490e-8b4c-93219e981ea4)

13. Select `Oculus Touch Controller Profile` under `Enabled Interaction Profiles` for Android

![13](https://github.com/user-attachments/assets/0371c38f-ea60-4b43-84a3-2cf32c9a95a5)

14. Select `Meta Quest Support` under `OpenXR Feature Groups` for Android

![14](https://github.com/user-attachments/assets/f060e659-841e-4245-beff-d29f8cafe85d)

# Configuring project settings

15. Select `Tags and Layers`

![15](https://github.com/user-attachments/assets/d4ca205b-4a3c-4cf8-880a-04523bbf5679)

16. Add `BIMOSRig` and `BIMOSMenu` under `Layers`
    - The layer number does not matter
    - The layers must not already be in use by any game objects

![16](https://github.com/user-attachments/assets/54729c3b-39a7-401e-bd02-2a898d4bd60a)

17. Select `Assets/Settings` under `Project`

![17](https://github.com/user-attachments/assets/7ce1e313-d0a8-46ab-8a5b-30762c5e7611)

18. Enable the `Decal` render feature in both `PC_Renderer` and `Mobile_Renderer` by selecting `Add Render Feature`
    - You may want to remove the `Screen Space Ambient Occlusion` render feature from `PC_Renderer` for better performance

![18](https://github.com/user-attachments/assets/3d662537-0452-4edb-9352-c4adc127ccb1)
![19](https://github.com/user-attachments/assets/c759858e-2713-4979-9bff-c746f77d6225)

# Importing sample assets

- In `Package Manager`, select `Samples` and `Import` the `Demo Assets` sample
  - The assets used in the demo will now be available in `Assets/Samples/BIMOS/1.x.x/Demo Assets`

![20](https://github.com/user-attachments/assets/2779b304-380d-4b29-8481-024a1a87cf09)

# Creating a new BIMOS scene
1. Select `File` → `New Scene`

![21](https://github.com/user-attachments/assets/20222fd6-7153-4e3a-a969-3d849a78662c)

2. Select `Standard (BIMOS)`

![22](https://github.com/user-attachments/assets/28d22d64-47dd-44f4-a813-20f76bbc73ea)

# Adding BIMOS to an existing scene

- In `Hierarchy`, select `+` → `BIMOS` → `Spawn Point`
  - Make sure to remove all cameras from the scene beforehand

![23](https://github.com/user-attachments/assets/749f6559-90ac-4b21-b532-a0b090ce0d3f)