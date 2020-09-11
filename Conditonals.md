Conditionals allow you to change what is displayed depending on the result of some variables. The syntax is **{{*conditional_variable*, *what to display if true*, *what to display if false*}}**

A variable can be "false" if the variable produces:
* **false** - From boolean variables like **{vsync}** and **{nether}**
* **?** - From light level variables, height map variables, and entity-type count. (So like **{light}**, **{chm}**, and **{monster}**)
* **"" (nothing)** - From variables like **{ms_tick}**, **{tps}**, and **{server_chunk_cache}**

Any other result than the three listed above will be considered "true" in conditionals.

### Example:

What if I wanted to show the nether equivalent coordinates, but when you're already in the nether it shows the overworld equivalent coordinates instead, but you want to show the correct label.
```
{{nether, "Overworld", "Nether"}}: &a{nx} {y} {nz}
```
* nether - Is the player in the nether?
* nx - Nether X equivalent
* nz - Nether Z equivalent
(the y coordinates are the same between the dimentions)