This hardware stores a FIFO (First in, first out) buffer of the 16 last keypresses sent to the robot. The keycodes are [the official USB specification](https://www.usb.org/sites/default/files/documents/hut1_12v2.pdf#page=4&zoom=auto,-182,106) scancodes (Chapter 10). 

### Hardware Info
|Interrupt / ID|Registers In |Registers Out|
|--------------|-------------|-------------|
|0x3           |N/A          |B            |

### Hardware Functions
|Function|
|--------|
|Gets the next keycode from the buffer and stores it in `B`. This will return 0 if there were no keypresses.|