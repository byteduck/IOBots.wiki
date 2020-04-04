This hardware moves the bot around the map.

### Hardware Info
|Interrupt / ID|Registers In |Registers Out|
|--------------|-------------|-------------|
|0x2           |A , B        |B, C, D      |

### Hardware Functions
|A  |Function|
|---|--------|
|0x0|Moves the bot forward one unit.|
|0x1|Rotates the bot clockwise 90 degrees.|
|0x2|Rotates the bot counterclockwise 90 degrees.|
|0x4|Rotates the bot's heading to `B`.|
|0x5|Returns the bot's x coordinate in `B`, y coordinate in `C`, and heading in `D`.|

### Headings
|Value|Cardinal Direction|Coordinate Direction|
|-----|------------------|--------------------|
|0    |North             |+Y                  |
|1    |East              |+X                  |
|2    |South             |-Y                  |
|3    |West              |-X                  |