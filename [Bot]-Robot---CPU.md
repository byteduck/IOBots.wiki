## Robot
A robot is placed in the world, and has a specific position (x and y coordinates ranging from 0 to 65535) and heading (North, East, South, West). It can have up to 255 pieces of hardware attached to it that perform different functions which are interacted with via interrupts. It can also have any amount of RAM. Programs are loaded into memory at 0x0. The robot's CPU is _very_ roughly based off of the Intel 8086 processor, albeit with a much simpler instruction set. So, knowing basic 8086 assembly is a good idea. **Words are two byte values, and are stored in memory in little-endian format.**

## Registers
|Register|Description|
|---------|-----------|
|A|Stores an arbitrary word.|
|B|Stores an arbitrary word.|
|C|Stores an arbitrary word.|
|D|Stores an arbitrary word.|
|PC|Points to the current location in memory being executed.|
|SP|Points to the current bottom location of the stack. Starts at the end of the robot's memory.|

## Flags
The FLAGS register cannot be read from or written to directly by programs, but is used for the inputs and outputs of many operations.
|Flag|Name|Description|
|----|----|-----------|
|ZF|Zero Flag|Indicates that the result of the last operation was 0.|
|CF|Carry Flag|Indicates that there was a carry out of the most significant bit during the last operation.|
|SF|Sign Flag|Indicates that the most significant bit of the result of the last operation was set.|
|OF|Overflow Flag|Currently unused.|
|HF|Halt Flag|Stops the CPU from executing instructions. Is set by the HLT operation.|

## Instructions
Instructions are at least two bytes each, plus one word for each immediate value operand. The first byte of the instruction is the opcode, and the second byte is the operand descriptor. For operands that have an immediate value, those values are stored in the words immediately after the 2-byte opcode. Thus, an instruction with two opcodes such as, both of which are an immediate value, would be 3 words (6 bytes) long in total.

### Operands
The first operand's type is described by the least significant four bits of the operand descriptor, and the second operand's type is described by the most significant four bits of the operand descriptor.

|4 bits of operand descriptor|Operand type|
|----------------------------|------------|
|0b0000|None|
|0b0001|A Register|
|0b0010|B Register|
|0b0011|C Register|
|0b0100|D Register|
|0b0101|Pointer in A Register|
|0b0110|Pointer in B Register|
|0b0111|Pointer in C Register|
|0b1000|Pointer in D Register|
|0b1001|Immediate Value|
|0b1010|Immediate Pointer|
|0b1011|A Register + Immediate Value|
|0b1100|B Register + Immediate Value|
|0b1101|C Register + Immediate Value|
|0b1110|D Register + Immediate Value|
|0b1111|Invalid|

### Opcodes
|Opcode|Instruction|Description|Operand Names|Operand Types|
|------|-----------|-----------|-------------|-------------|
|0x00|NOP|Does nothing.
|0x01|MOV|Transfers `Src` to `Dest`.|Dest, Src|mem/reg, mem/reg/imm|
|0x02|JMP|Jumps execution to `Location` in memory.|Location|mem/reg/imm|
|0x03|CALL|Pushes the current execution location to the stack and calls a function at `Location` in memory.|Location|mem/reg/imm|
|0x04|RET|Returns from a function, popping the location to jump to from the stack.|
|0x05|ADD|Adds `Src` to `Dest`.|Dest, Src|mem/reg, mem/reg/imm|
|0x06|SUB|Subtracts `Src` from `Dest`.|Dest, Src|mem/reg, mem/reg/imm|
|0x07|MUL|Multiplies `Src` by `Dest`.|Dest, Src|mem/reg, mem/reg/imm|
|0x08|DIV|Divides `Src` by `Dest`.|Dest, Src|mem/reg, mem/reg/imm|
|0x09|SHL|Shifts `Dest` left by `Amount` bits.|Dest, Amount|mem/reg, mem/reg/imm|
|0x0A|SHR|Shifts `Dest` right by `Amount` bits.|Dest, Amount|mem/reg, mem/reg/imm|
|0x0B|AND|Performs a bitwise and on `Dest` with `Src`.|Dest, Amount|mem/reg, mem/reg/imm|
|0x0C|OR|Performs a bitwise or on `Dest` with `Src`.|Dest, Src|mem/reg, mem/reg/imm|
|0x0D|XOR|Performs a bitwise xor on `Dest` with `Src`.|Dest, Src|mem/reg, mem/reg/imm|
|0x0E|NOT|Performs a bitwise not on `Dest`.|Dest|mem/reg|
|0x0F|CMP|Compares `Dest` to `Src` by subtracting `Src` from `Dest`. None of the operands are changed.|Dest, Src|mem/reg, mem/reg/imm|
|0x10|JZ|Jumps to `Location` if the zero flag is set.|Location|mem/reg/imm|
|0x11|JL|Jumps to `Location` if the sign flag is not equal to the overflow flag.|Location|mem/reg/imm|
|0x12|JLE|Jumps to `Location` if the sign flag is not equal to the overflow flag OR the zero flag is set.|Location|mem/reg/imm|
|0x13|JG|Jumps to `Location` if the sign flag is equal to the overflow flag.|Location|mem/reg/imm|
|0x14|JGE|Jumps to `Location` if the sign flag is equal to the overflow flag OR the zero flag is set.|Location|mem/reg/imm|
|0x15|INT|Calls interrupt `Interrupt`.|Interrupt|mem/reg/imm|
|0x16|PUSH|Pushes `Src` to the stack.|Src|mem/reg/imm|
|0x17|POP|Pops from the stack into `Dest`.|Dest|mem/reg|
|0x18|HLT|Halts the CPU.|

## Interrupts
Interrupts are called with the `INT` instruction. Interupt 0x0 prints debug info about the robot to the console, and the rest of the interrupts are used to interface with hardware. See the hardware wiki page for more info.