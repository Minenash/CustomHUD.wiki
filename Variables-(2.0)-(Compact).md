1.18
<details>
<summary><h3>Top Left, Section 1:</h3></summary>

|Line| Variable         | Description                                     | Number Value     | Boolean Value        | Flags          |
|----|------------------|-------------------------------------------------|------------------|----------------------|----------------|
|  1 | {version}        | The minecraft version. (Ex: `1.16.2`, `20w34a`) | length of output | length of output > 0 | [String](link) |
|  1 | {client_version} | Game Version: (probably `fabric`)               | length of output | length of output > 0 | [String](link) |
|  1 | {modded_name}    | Client Brand Name: (probably `Fabric`)          | length of output | length of output > 0 | [String](link) |
|||||||
|  2 | {fps}           | Frames per Second                                 | the fps                           | `true`                                               | None           |
|  2 | {max_fps}       | Fps Limit set in the settings.  `-` if set to max | the max fps                       | `true` if the limit is set to max, `false` otherwise | None           |
|  2 | {vsync}       | If vsync is enabled or not | 0 (off), 1 (on) | if vsync is enabled | None           |
|  2 | {graphics_mode} | Graphics Quality (Fast, Fancy, or Fabulous)       | 0 (fast), 1 (fancy), 2 (fabulous) | `true`                                               | [String](link) |
|  2 | {clouds}        | Cloud Quality (Off, Fast, Fancy)                  | 0 (off), 1 (fast), 2 (fancy)      | if clouds are on                                     | [String](link) |
|  2 | {biome_blend}   | The player's biome blend setting                  | the biome blend                   | if biome blend is enabled                            | None           |
|||||||
|  3 | {ms_ticks}                | The time it takes for a tick on the integrated server in milliseconds.<br> - **Singleplayer Only** - Related: [{tps}](link) | the millisecond it takes for a tick | if it can get the value<br>(aka you're in singleplayer) | None  |
|  3 | {tx} / {packets_sent}     | Number of packets sent by the client to the server                                                                          | number of packets                   | `true`                                                  | None  |
|  3 | {rx} / {packets_received} | Number of packets received by the client from the server                                                                    | number of packets                   | `true`                                                  | None  |
|||||||
|  4 | {chunks_rendered}            | Number of chunks being rendered                  | number of chunks    | `true`                   | None  |
|  4 | {chunks_loaded}              | Number of chunks in the loaded area              | number of chunks    | `true`                   | None  |
|||||||
|  5 | {entities_rendered}          | Number of entities being rendered                | entities rendered   | if more than 0 entities  | None  |
|  5 | {entities_loaded}            | Total entities in the loaded area                | total entities      | if more than 0 entities  | None  |
|  5 | {sd} / {simulation_distance} | Simulation Distance set in the settings          | simulation distance | `true`                   | None  |
|||||||
|  6 | {p} / {particles}            | Number of particles visable or loaded (not sure) | number of particles | if more than 0 particles | None  |
|  6 | {entities_loaded}            | Total entities in the loaded area (again)               | total entities      | if more than 0 entities  | None  |
|||||||
|  9 | {dimension_id}               | The id of the dimension the player is in. Ex: “minecraft:overworld”, “minecraft:the_nether” | length of output | length of output > 0 | [String](link) |
|  9 | {fc} / {force_loaded_chunks} | Number of forced loaded chunks                                                              | number of chunks | number of chunks > 0 | None           |

</details>