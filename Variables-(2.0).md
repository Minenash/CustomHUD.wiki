1.18
<details>
<summary><h3>Top Left, Section 1:</h3></summary>

**Line 1:**
| Variable         | Description                                     | Number Value     | Boolean Value        | Flags          |
|------------------|-------------------------------------------------|------------------|----------------------|----------------|
| {version}        | The minecraft version. (Ex: `1.16.2`, `20w34a`) | length of output | length of output > 0 | [String](link) |
| {client_version} | Game Version: (probably `fabric`)               | length of output | length of output > 0 | [String](link) |
| {modded_name}    | Client Brand Name: (probably `Fabric`)          | length of output | length of output > 0 | [String](link) |

**Line 2:**
| Variable        | Description                                       | Num Value                         | Bool Value                                           | Flags          |
|-----------------|---------------------------------------------------|-----------------------------------|------------------------------------------------------|----------------|
| {fps}           | Frames per Second                                 | the fps                           | `true`                                               | None           |
| {max_fps}       | Fps Limit set in the settings.  `-` if set to max | the max fps                       | `true` if the limit is set to max, `false` otherwise | None           |
| {vsync}       | If vsync is enabled or not | 0 (off), 1 (on) | if vsync is enabled | None           |
| {graphics_mode} | Graphics Quality (Fast, Fancy, or Fabulous)       | 0 (fast), 1 (fancy), 2 (fabulous) | `true`                                               | [String](link) |
| {clouds}        | Cloud Quality (Off, Fast, Fancy)                  | 0 (off), 1 (fast), 2 (fancy)      | if clouds are on                                     | [String](link) |
| {biome_blend}   | The player's biome blend setting                  | the biome blend                   | if biome blend is enabled                            | None           |

**Line 3:**
| Variable                  | Description                                                                                                                 | Num Value                           | Bool Value                                              | Flags |
|---------------------------|-----------------------------------------------------------------------------------------------------------------------------|-------------------------------------|---------------------------------------------------------|-------|
| {ms_ticks}                | The time it takes for a tick on the integrated server in milliseconds.<br> - **Singleplayer Only** - Related: [{tps}](link) | the millisecond it takes for a tick | if it can get the value<br>(aka you're in singleplayer) | None  |
| {tx} / {packets_sent}     | Number of packets sent by the client to the server                                                                          | number of packets                   | `true`                                                  | None  |
| {rx} / {packets_received} | Number of packets received by the client from the server                                                                    | number of packets                   | `true`                                                  | None  |

**Line 4:**
| Variable                     | Description                                      | Num Value           | Bool Value               | Flags |
|------------------------------|--------------------------------------------------|---------------------|--------------------------|-------|
| {chunks_rendered}            | Number of chunks being rendered                  | number of chunks    | `true`                   | None  |
| {chunks_loaded}              | Number of chunks in the loaded area              | number of chunks    | `true`                   | None  |

**Line 5:**
| Variable                     | Description                                      | Num Value           | Bool Value               | Flags |
|------------------------------|--------------------------------------------------|---------------------|--------------------------|-------|
| {entities_rendered}          | Number of entities being rendered                | entities rendered   | if more than 0 entities  | None  |
| {entities_loaded}            | Total entities in the loaded area                | total entities      | if more than 0 entities  | None  |
| {sd} / {simulation_distance} | Simulation Distance set in the settings          | simulation distance | `true`                   | None  |

**Line 6:**
| Variable                     | Description                                      | Num Value           | Bool Value               | Flags |
|------------------------------|--------------------------------------------------|---------------------|--------------------------|-------|
| {p} / {particles}            | Number of particles visable or loaded (not sure) | number of particles | if more than 0 particles | None  |
| {entities_loaded}            | Total entities in the loaded area                | total entities      | if more than 0 entities  | None  |

***Line 7 & 8 Not Available***

**Line 9:**
| Variable                     | Description                                                                                 | Num Value        | Bool Value           | Flags          |
|------------------------------|---------------------------------------------------------------------------------------------|------------------|----------------------|----------------|
| {dimension_id}               | The id of the dimension the player is in. Ex: “minecraft:overworld”, “minecraft:the_nether” | length of output | length of output > 0 | [String](link) |
| {fc} / {force_loaded_chunks} | Number of forced loaded chunks                                                              | number of chunks | number of chunks > 0 | None           |


</details>