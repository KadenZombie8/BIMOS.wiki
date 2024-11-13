# SpawnPoint
- Marks a place the player can spawn in
- The placeholder model indicates the starting centre position and direction
  - This is relative to the play-space centre

# SpawnPointManager
- Manages which `SpawnPoint` the player spawns in
  - Can be changed by calling `SetSpawnPoint(spawnPoint)`
- Call `Respawn()` from another script to respawn the player at the current `SpawnPoint`
- Change `StartGravity` for different acceleration by gravity upon start
- Spawns `SpecialPrefab` in front of the player upon respawn
  - `SpecialPrefab` is destroyed on death and re-instantiated on respawn
  - `Special Offset` determines the local offset from the `SpawnPoint` at which `SpecialPrefab` spawns 