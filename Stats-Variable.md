The stats variable allows you to get the value from a minecraft statistic.

**Typed Statistics:**
`{stat:<type>:<value>}`
|    Type   | Value     | Example                    |
|:---------:|-----------|----------------------------|
|   mined   |  block_id | {stat:mined:stone}         |
|  crafted  |  item_id  |  {stat:crafted:oak_planks} |
|    used   |  item_id  | {stat:used:apple}          |
|   broken  |  item_id  | {stat:broken:iron_pickaxe} |
| picked_up |  item_id  | {stat:picked_up:stone}     |
|  dropped  |  item_id  | {stat:dropped:diamonds}    |
|   killed  | entity_id | {stat:killed:cow}          |
| killed_by | entity_id | {stat:killed_by:player}    |

**General Statistics:**
|           Stat          | Formatter |
|:-----------------------:|:---------:|
|        leave_game       |  default  |
|        play_time        |    time   |
|     total_world_time    |    time   |
|     time_since_death    |    time   |
|     time_since_rest     |    time   |
|        sneak_time       |    time   |
|       walk_one_cm       | distance  |
|      sprint_one_com     | distance  |
|   walk_on_water_one_cm  | distance  |
|       fall_one_cm       | distance  |
|        fly_one_cm       | distance  |
| walk_under_water_one_cm | distance  |
|     minecart_one_cm     | distance  |
|       boat_one_cm       | distance  |
|        pig_one_cm       | distance  |
|       horse_one_cm      | distance  |
|      aviate_one_cm      | distance  |
|       swim_one_sm       | distance  |