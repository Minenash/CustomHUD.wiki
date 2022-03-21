1.18
<details>
<summary><h3>Left Side, Section 1:</h3></summary>

|Line| Variable         | Description                                     | Number Value     | Boolean Value        | Flags          |
|:----:|------------------:|-------------------------------------------------|:------------------:|:----------------------:|:----------------:|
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
|  4 | {chunks_culling}     | If Chunk culling is on                                                              | 0 (off), 1 (on)   | if chunk culling is on | None  |
|  4 | {render_distance}    | The player’s render distance setting                                                | render distance   | if more than 0         | None  |
|  4 | {queued_tasks}       | Pending chunks to be batched (pC in the F3 screen)                                  | pending chunks    | if more than 0         | None  |
|  4 | {upload_queue}       | Pending uploads to video card (pU in the F3 screen)                                 | pending upload    | if more than 0         | None  |
|  4 | {buffer_count}       | Available buffers to use in the batching process. (aB in the F3 screen)             | available buffers | if more than 0         | None  |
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

<details>
<summary><h3>Left Side, Section 2:</h3></summary>

|Line| Variable | Description                             | Num Value    | Bool Value | Flags             |
|:----:|------------------:|-------------------------------------------------|:------------------:|:----------------------:|:----------------:|
|  1 | {x}      | The player’s x coordinate, Ex: 320.153  | x coordinate | `true`     | [Precision](link) |
|  1 | {y}      | The player’s y coordinate, Ex: 80.459   | y coordinate | `true`     | [Precision](link) |
|  1 | {z}      | The player’s z coordinate, Ex: 1200.963 | z coordinate | `true`     | [Precision](link) |
|  2 | {bx} / {block_x} | The x coordinate of the block the player’s feet is at. Ex: 320  | x coordinate | `true`     | None  |
|  2 | {by} / {block_y} | The y coordinate of the block the player’s feet is at. Ex: 80   | y coordinate | `true`     | None  |
|  2 | {bz} / {block_z} | The z coordinate of the block the player’s feet is at. Ex: 1200 | z coordinate | `true`     | None  |
|  3 | {icx} / {in_chunk_x} | The player’s x coordinate inside the chunk (bound between 0-15)                      | in chunk x | `true`     | None  |
|  3 | {icy} / {in_chunk_y} | The player’s y coordinate inside the chunk (bound between 0-15)                      | in chunk y | `true`     | None  |
|  3 | {icz} / {in_chunk_z} | The player’s z coordinate inside the chunk (bound between 0-15)                      | in chunk z | `true`     | None  |
|  3 | {cx} / {chunk_x}     | The chunk’s x coordinate (so every 16 blocks in the x direction, this goes up by 1) | chunk x    | `true`     | None  |
|  3 | {cy} / {chunk_y}     | The chunk’s y coordinate (so every 16 blocks in the y direction, this goes up by 1) | chunk y    | `true`     | None  |
|  3 | {cz} / {chunk_z}     | The chunk’s z coordinate (so every 16 blocks in the z direction, this goes up by 1) | chunk z    | `true`     | None  |
|  4 | {facing}                                                   | The cardinal direction the player is facing. (North, South, East, West)                                                                | length of output           | `true`                                      | [String](link)    |
|  4 | {facing_towards_pn_word}<br>OR<br>{facing_towards_pn_sign} | If the player is looking at the positive or negative direction of the axis <br>- Word: `positive` or `negative` <br>- Sign: `+` or `-` | 0 (negative), 1 (positive) | if facing a positive direction (east/south) | [String](link)    |
|  4 | {facing_towards_xz}                                        | Which horizontal axis the player is facing (x or z)                                                                                    | length of output           | `true`                                      | [String](link)    |
|  4 | {yaw}                                                      | The yaw rotation of the player                                                                                                         | the yaw                    | if the yaw is positive                      | [Precision](link) |
|  4 | {pitch}                                                    | The pitch rotation of the player                                                                                                       | the pitch                  | if the pitch is positive                    | [Precision](link) | 
|  5 | {light} / {client_light}             | The total light level of where the player is.                                       | light level            | `false` if can't get info | None  |
|  5 | {light_sky} / {client_light_sky}     | The light level of where the player is that’s from the sky (reported by the client) | light level from sky   | `false` if can't get info | None  |
|  5 | {light_block} / {client_light_block} | The light level of where the player is that’s from blocks (reported by the client)  | light level from block | `false` if can't get info | None  |
|  6 | {chs}    | The Y coordinate of the highest non-air block at the player’s X/Z coordinate. (reported by the client)                                          | the y coordinate | `false` if can't get info | None  |
|  6 | {chm}    | The Y coordinate of the highest block at the player’s X/Z coordinate that has a blocking-motion material or is liquid. (reported by the client) | the y coordinate | `false` if can't get info | None  |
|  7 | {shs}    | The Y coordinate of the highest non-air block at the player’s X/Z coordinate. (reported by the server)                                               | the y coordinate | `false` if can't get info | None  |
|  7 | {shm}    | The Y coordinate of the highest block at the player’s X/Z coordinate that has a blocking-motion material or is liquid. (reported by the server)      | the y coordinate | `false` if can't get info | None  |
|  7 | {sho}    | The Y coordinate of the highest block at the player’s X/Z coordinate that has a blocking-motion material. (reported by the server)                   | the y coordinate | `false` if can't get info | None  |
|  7 | {shm}    | The Y coordinate of the highest block at the player’s X/Z coordinate that has a blocking-motion material or is liquid. (reported by the server)      | the y coordinate | `false` if can't get info | None  |
|  7 | {shml}   | The Y coordinate of the highest block at the player’s X/Z coordinate that has a blocking-motion material and is not leaves. (reported by the server) | the y coordinate | `false` if can't get info | None  |
|  8 | {biome_id} | The id of the biome the player is in. Ex: “minecraft:plains”, “minecraft:desert” <br>- Related: [{biome}](link) | length of output | length of output > 0 | [String](link) |
|  9 | {local_difficulty}         | Shows the difficulty of the chunk the player is in           | the local difficulty         | `true`     | [Precision](link) |
|  9 | {clamped_local_difficulty} | Shows the difficulty of the chunk the player is in (clamped) | the clamped local difficulty | `true`     | [Precision](link) |
|  9 | {day}                      | The number of in-game days the player has been in the world  | number of days               | `true`     | [Precision](link) |
| 13 | {sc} / {spawn_chunks}        | The total amount of spawn chunks in the world (usually 289).             | number of spawn chunks | if greater than 0 | None  |
| 13 | {monsters}                   | Total amount of monsters in the loaded chunks                            | number of mobs         | if greater than 0 | None  |
| 13 | {creatures}                  | The total amount of creatures in the loaded chunks                       | number of mobs         | if greater than 0 | None  |
| 13 | {ambient_mobs}               | The total amount of ambient mobs in the loaded chunks                    | number of mobs         | if greater than 0 | None  |
| 13 | {water_creatures}            | The total amount of water creatures in the loaded chunks                 | number of mobs         | if greater than 0 | None  |
| 13 | {water_ambient_mobs}         | The total amount of ambient water mobs in the loaded chunks              | number of mobs         | if greater than 0 | None  |
| 13 | {underground_water_creature} | The total amount of underground water creature mobs in the loaded chunks | number of mobs         | if greater than 0 | None  |
| 13 | {axolotls}                   | The total amount of axolotls in the loaded chunks                        | number of mobs         | if greater than 0 | None  |
| 13 | {misc_mobs}                  | The total amount of miscellaneous mobs in the loaded chunks              | number of mobs         | if greater than 0 | None  |
| 14 | {sounds} / {streaming_sounds}         | The number of streaming sounds currently playing (like breaking/placing blocks) | number of spawn chunks | if greater than 0 | None  |
| 14 | {max_sounds} / {max_streaming_sounds} | The max amount of streaming sounds that can play at once                        | number of mobs         | if greater than 0 | None  |
| 14 | {static_sounds}                       | The number of static sounds currently playing (ambient sounds)                  | number of mobs         | if greater than 0 | None  |
| 14 | {max_static_sounds}                   | The max amount of static sounds that can play at once                           | number of mobs         | if greater than 0 | None  |
| 14 | {mood}                                | How close the player is to the next mood ambience sound being played            | number of mobs         | if greater than 0 | None  |

</details>