Empty lines caused by empty arguments get ignored. So any lines you manually put into the profile files, will stay, but if that's your only argument on a line, then you won't have an empty line.

### A list of all available arguments

**Variable**|**Description**|**conditional**
-----:|-----|:-----:
 | | 
{fps}|Frames per Second|no
{max\_fps}|Fps Limit set in the settings. `inf` if set to max|no
{vsync}|If vsync is enabled or not|yes
{version}|The minecraft version. (Ex: `1.16.2`, `20w34a`)|no
{client\_version}| |no
{modded\_name}|If you’re using Fabric, this is almost guaranteed to be “fabric”|no
{graphics\_mode}|Graphics Quality (Fast, Fancy, or Fabulous)|no 
{clouds}|Cloud Quality (Off, Fast, Fancy) (If off, it displays nothing)|yes
{biome\_blend}|The player's biome blend setting|no
{ms\_ticks}|The time it takes for a tick on the integrated server.<br>- Only works in **singleplayer**, will be blank otherwise.|yes
{tps}|How many ticks happen evert second on the integrated server. Maxes to 20.<br>- Only works in **singleplayer**, will be blank otherwise.|yes
{server\_brand}|"The server type. Ex: Fabric, Spigot, etc|no
{tx} / {packets\_sent}|Number of packets sent by the client.|no
{rx} / {packets\_received}|Number of packets received by the client.|no
{chunks\_rendered}|Number of chunks being rendered|no
{chunks\_loaded}|Number of chunks in the loaded area|no
{chunks\_culling}|If Chunk culling is on|yes
{render\_distance}|The player’s render distance setting|no
{queued\_tasks}|Pending chunks to be batched (pC in the F3 screen)|no
{upload\_queue}|Pending uploads to video card (pU in the F3 screen)|no
{buffer\_count}|Available buffers to use in the batching process. (aB in the F3 screen)|no
{entities\_rendered}|Number of entities being rendered|no
{entities\_loaded}|Total entities in the loaded area|no
{p} / {particles}|Number of particles visable or loaded (not sure)|no
{dimension}|The dimention the player is in. Ex: “Overworld”, “The Nether”, "The End"|no
{dimension\_id}|The id of the dimension the player is in. Ex: “minecraft:overworld”, “minecraft:the\_nether”|no
{overworld}|If the player is in the overworld. Mainly added to go along with {nether}|yes
{nether}|If the player is in the nether. Mainly added for {nether\_x} and {nether\_z}|yes
{end}|If the player is in the end Mainly added to go along with {nether}|yes
{fc} / {force\_loaded\_chunks}|Number of forced loaded chunks|no
{x}|The player’s x coordinate, Ex: 320.153|no
{y}|The player’s y coordinate, Ex: 80.459|no
{z}|The player’s z coordinate, Ex: 1200.963|no
{bx} / {block\_x}|The x coordinate of the block the player’s feet is at. Ex: 320|no
{by} / {block\_y}|The y coordinate of the block the player’s feet is at. Ex: 80|no
{bz} / {block\_z}|The z coordinate of the block the player’s feet is at. Ex: 1200|no
{nx} / {nether\_x}|The nether equivalent of the player’s x coordinate. (If already in the nether, then the overworld equivalent)|no
{nz} / {nether\_z}|The nether equivalent of the player’s z coordinate. (If already in the nether, then the overworld equivalent)|no
{tbx} / {target\_x}|The x coordinate of the block the player’s looking at|yes
{tby} / {target\_y}|The y coordinate of the block the player’s looking at|yes
{tbz} / {target\_z}|The z coordinate of the block the player’s looking at|yes
{icx} / {in\_chunk\_x}|The player’s x coordinate inside the chunk (bound between 0-15)|no
{icy} / {in\_chunk\_y}|The player’s y coordinate inside the chunk (bound between 0-15)|no
{icz} / {in\_chunk\_z}|The player’s z coordinate inside the chunk (bound between 0-15)|no
{cx} / {chunk\_x}|"The chunk’s x coordinate (so every 16 blocks in the x direction, this goes up by 1)|no
{cy} / {chunk\_y}|"The chunk’s y coordinate (so every 16 blocks in the y direction, this goes up by 1)|no
{cz} / {chunk\_z}|"The chunk’s z coordinate (so every 16 blocks in the z direction, this goes up by 1)|no
{facing}|"The cardinal direction the player is facing. (North, South, East, West)|no
{facing\_towards\_xz}|Which horizontal axis the player is facing (x or z)|no
{facing\_towards\_pn\_word}|If the player is looking at the positive or negative direction of the axis (positive or negative)|no
{facing\_towards\_pn\_sign}|If the player is looking at the positive or negative direction of the axis (+ or -)|no
{yaw}|The yaw rotation of the player|no
{pitch}|The pitch rotation of the player|no
{light} / {client\_light}|The total light level of where the player is.|yes
{light\_sky} / {client\_light\_sky}|The light level of where the player is that’s from the sky (reported by the client)|yes
{light\_block} / {client\_light\_block}|The light level of where the player is that’s from blocks (reported by the client)|yes
{server\_light\_sky}|The light level of where the player is that’s from the sky (reported by the server)|yes
{server\_light\_block}|The light level of where the player is that’s from blocks (reported by the server)|yes
{chs}|The Y coordinate of the highest non-air block at the player’s X/Z coordinate. (reported by the client) |yes
{chm}|The Y coordinate of the highest block at the player’s X/Z coordinate that has a blocking-motion material or is liquid. (reported by the client)|yes
{shs}|The Y coordinate of the highest non-air block at the player’s X/Z coordinate. (reported by the server) |yes
{sho}|The Y coordinate of the highest block at the player’s  X/Z coordinate that has a blocking-motion material. (reported by the server)|yes
{shm}|The Y coordinate of the highest block at the player’s X/Z coordinate that has a blocking-motion material or is liquid. (reported by the server)|yes
{shml}|The Y coordinate of the highest block at the player’s X/Z coordinate that has a blocking-motion material and is not leaves. (reported by the server)|yes
{biome}|The biome the player is in. Ex: “Plains", “Desert”|no
{biome\_id}|The id of the biome the player is in. Ex: “minecraft:plains”, “minecraft:desert”|no
{local\_difficulty}|Shows the difficulty of the chunk the player is in|no
{clamped\_local\_difficulty}|Shows the difficulty of the chunk the player is in (clamped)|no
{day}|The number of in-game days the player has been in the world.|no
{sc} / {spawn\_chunks}|The total amount of spawn chunks in the world (usually 289). |no
{monsters}|Total amount of monsters in the loaded chunks|no
{creatures}|The total amount of creatures in the loaded chunks|no
{ambient\_mobs}|The total amount of ambient mobs in the loaded chunks|no
{water\_creatures}|The total amount of water creatures in the loaded chunks|no
{water\_ambient\_mobs}|The total amount of ambient water mobs in the loaded chunks|no
{misc\_mobs}|The total amount of miscellaneous mobs in the loaded chunks|no
{sounds} / {streaming\_sounds}|The number of streaming sounds currently playing (like breaking/placing blocks)|no
{max\_sounds} / {max\_streaming\_sounds}|The max amount of streaming sounds that can play at once|no
{static\_sounds} / {max\_static\_sounds}|The number of static sounds currently playing (ambient sounds)|no
{mood}|The max amount of static sounds that can play at once|no
{java\_version}|The version of java|no
{java\_bit}|If the java running is 32bit or 64bit|no
{memory\_used\_percentage}|Percentage of used memory to total memory|no
{memory\_used}|Memory being used|no
{total\_memory}|Total memory minecraft has access to|no
{allocated\_percentage}|Percentage of allocated to total memory|no
{allocated}|Total memory will attempt to use|no
{client\_chunk\_cache\_capacity}|The most chunks that can be loaded on the client. |no
{client\_chunk\_cache}|The number of loaded chunks|no
{server\_chunk\_cache}|Chunks loaded on the server?|yes
{display\_width}|Minecraft’s windows width|no
{display\_height}|Minecraft’s windows height|no
{mods}|The amount of mods installed|no
{ping}|The ping to the server|yes
{address}|The address (as written in the address field) of the server|yes
{velocity_xz}| Horizontal (XZ) velocity in blocks per second|no
{velocity_y}| Vertical (Y) velocity in blocks per second|no
{velocity_xyz}| Total (XYZ) velocity in blocks per second|no
{velocity_xz_kmh}| Horizontal (XZ) velocity in kilometers per hour (km/h)|no
{velocity_y_kmh}| Vertical (Y) velocity in kilometers per hour (km/h)|no
{velocity_xyz_kmh}| Total (XYZ) velocity in kilometers per hour (km/h)|no
{hour} / {hour12}|In Minecraft’s time scale|no
{hour24}|In Minecraft’s time scale|no
{minute}|In Minecraft’s time scale|no
{am\_pm}|In Minecraft’s time scale|no
{real\_time:*time\_format*}|Displays the irl time, based on the format in *time\_format*. For formatting look [here](https://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html)|no*

no*: The only way to get a result that is "false" is if you don't give a format.