## The wiki has moved!<br>New Page: https://customhud.dev/v2/references/profile_sections.html

**Profile Structure:**
```
//Put Any Global Flags Here

==Section:TopLeft==
//Whatever you want to show in the top left corner


==Section:TopRight==
//Whatever you want to show in the top right corner


==Section:BottomLeft==
//Whatever you want to show in the bottom left corner


==Section:BottomRight==
//Whatever you want to show in the bottom right corner
```

Each section is **optional**, and **order doesn't matter**. If you only want the TopLeft section, then you don't need any section headers


***
## Global Flags:
```
==<flag>:<value>==
```
|       Flag      |               Description              |     Type     |      Default      |
|:---------------:|:--------------------------------------:|:------------:|:-----------------:|
| ForegroundColor | Color of the text                      |  0xAARRGGBB  |     0xFFFFFFFF    |
| BackgroundColor | Color of the background                |  0xAARRGGBB  |     0x44000000    |
|      Scale      | Scale of the hud                       |    Decimal   |        1.0        |
|   LineSpacing   | How much space there is between lines  |    Integer   |         2         |
|   TargetRange   | How far does the target variables work |    Integer   |         20        |
|    TextShadow   | Should the text have a shadow          | true / false |        true       |
|   [Font](https://github.com/Minenash/CustomHUD/wiki/Fonts)  | Font the text should be rendered in    |  Identifier  | minecraft:default |

Examples:
```
==ForegroundColor:0xFF00DD00==
==BackgroundColor:0xAA000000==
==Scale:0.75==
==LineSpacing:4==
==TargetRange:20==
==Font:minecraft:illageralt==
==TextShadow:false==
```
***
## Section Options
```
==Section: <corner>==
==Section: <corner>, <x_offset>==
==Section: <corner>, <x_offset>, <y_offset>==
==Section: <corner>, <x_offset>, <y_offset>, <hide_on_chat>==
==Section: <corner>, <x_offset>, <y_offset>, <hide_on_chat>, <width>==
```
|    Option    |                      Description                      |                   Type                  | Default |
|:------------:|:-----------------------------------------------------|:---------------------------------------:|:-------:|
|    corner    | Which corner this section appears in                  | TopLeft / BottomLeft<br>TopRight / BottomRight |   N/A   |
|   x_offset   | Left/Right offset                                     |                 Integer                 |    0    |
|   y_offset   | Up/Down offset                                        |                 Integer                 |    0    |
| hide_on_chat | Should this section hide when the chat screen is open |               true / false              |  false  |
|     width    | How wide the background is. -1 means it fits to the content of the line |      Integer          |    -1    |
