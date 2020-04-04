This piece of hardware can store data that will persist across reboots of the robot.

### Hardware Info
|Interrupt / ID|Registers In |Registers Out|
|--------------|-------------|-------------|
|0x1           |A , B , C , D|N/A          |

### Hardware Functions
|A  |Function|
|---|--------|
|0x0|Reads the two-byte word from storage at `B` and pushes it to the stack.|
|0x1|Sets the two-byte word in storage at `B` to `C`.|
|0x2|Copies `C` two-byte words from storage starting at `B` and to the bot's memory starting at `D`.|
|0x3|Copies `C` two-byte words from the bot's memory starting at `D` to the storage starting at `B`.|