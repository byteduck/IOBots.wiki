The assembler for the robot's CPU is extremely similar in syntax to [NASM](https://en.wikipedia.org/wiki/Netwide_Assembler). This wiki will not teach you how to program in assembly, so I would recommend learning NASM before attempting to use this.

### Instructions
Instructions are written with the operation name followed by the operands (if any) separated by commas.

Surrounding an operand with brackets will use it as a pointer. For example, `mov A, [B]` would store the value in memory pointed to by the B register into the A register. `mov [A], B` would move the value of the B register into the location in memory pointed to by the A register.

You can also add something to a register and use it as an operand. For example, `mov A, B + 2` would set the A register to the value of the B register plus two. You cannot combine this with brackets to use it as a pointer, and you cannot add two registers.

### Special instructions and Preprocessor Directives
* `.define X Y`: Defines X as Y, similar to `#define` in C.
* labels: Marks a location in memory of the compiled program that can be referenced from somewhere else. Commonly used for JMPing to a location in the program or for marking variables.
* `.dw X`: Put a word (2 byte little-endian value) at this location in the compiled program with value X.
* Comments: Use a semicolon (`;`) to make comments in the code.

### Example programs
This example program uses the KeyboardHardware to move the bot according to keypresses.
```assembly
;A sample program that moves with the arrow keys on the keyboard.
.define INT_MOVEMENT 0x2
.define INT_KEYBOARD 0x3

.define MOVE         0x0
.define ROTATE       0x3

.define NORTH        0x0
.define EAST         0x1
.define SOUTH        0x2
.define WEST         0x3

.define KEY_RIGHT    0x4F
.define KEY_LEFT     0x50
.define KEY_UP       0x51
.define KEY_DOWN     0x52

loop:

int INT_KEYBOARD ;Query the keyboard for a keypress
cmp B, 0         ;Compare the keycode to 0
jz loop          ;Go back to the beginning of the loop if it's 0 (no keypress)

down:
cmp B, KEY_DOWN
jnz up
mov B, SOUTH
jmp move

up:
cmp B, KEY_UP
jnz left
mov B, NORTH
jmp move

left:
cmp B, KEY_LEFT
jnz right
mov B, WEST
jmp move

right:
cmp B, KEY_RIGHT
jnz loop
mov B, EAST
jmp move

move:
mov A, ROTATE
int INT_MOVEMENT
mov A, MOVE
int INT_MOVEMENT

jmp loop
```

This example program reads a value from a location in memory into the A register, adds one to it, and stores it back into that location.

```assembly
mov A, [myVar]
add A, 1
mov [myVar], A

myVar:
.dw 0x69EF
```