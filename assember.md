# PyBox Assember.

File: assembler.py

Python version: 3.8.x

| Argument | Short | Description |
|----------|-------|-------------|
| -h | -h | Help message |
| --asmfile | -i | Input file written in PyBox assembly |
| --binfile | -o | Output binary file, machine code for the PyBox CPU |

Output binary file has the .dat extension.

Assembly definition:

Comments start with the # character, everything after that symbol is ignored by the assembler, it can be alone or after an assembly instruction.

Blank lines are ignored.

All instructions are Jump capable except for the two function instructions (FNC/FNR) as they do their own jump operation. The jump instructions look at the Flags register, all ALU operations update the FLAGs register but CPY, SET, FNC, and FNR instructions don't.

All ALU operations are 'non destructive', they set the ALU Output register to the result but the A or B registers are not changed. The COPY instruction and the SET instructions are exceptions that will set the B register not the ALU Output register.

| Instruction | Description |
|-------------|-------------|
| [CPY](instructions/cpy) | Copy Source to Destination |
| [ST0](instructions/st0) | Set ALU Output Register to 0 |
| [ST1](instructions/st1) | Set ALU Output Register to 1 |
| [STN](instructions/stn) | Set ALU Output Register to -1 (2s-compliment signed value) |
| [INC](instructions/inc) | Increment the value in the Source register and output it to the ALU Output Register |
| [DEC](instructions/dec) | Decrement the value in the Source register and output it to the ALU Output Register |
| [ADD](instructions/add) | Add the value in the A register to the value in the B register and output it to the ALU Output Register |
| [SUB](instructions/sub) | Subtract the value in the B register from the value in the A register (A-B) and output it to the ALU Output Register |
| [MUL](instructions/mul) | Multiply the value in the A register by the value in the B register (A*B) and output it to the ALU Output Register |
| [DIV](instructions/div) | Divide the value in the A register by the value in the B register and output it to the ALU Output Register |
| [AND](instructions/and) | Logic AND the value in the A register with the value in the B register and output it to the ALU Output Register |
| [ORR](instructions/orr) | Logic OR the value in the A register with the value in the B register and output it to the ALU Output Register |
| [NOT](instructions/not) | Logic NOT the value in the A register and output it to the ALU Output Register |
| [NEG](instructions/neg) | Negate (sign flip) the value in the A register and output it to the ALU Output Register |
| [BSL](instructions/bsl) | Bit Shift Left the value in the A register and output it to the ALU Output Register |
| [BSR](instructions/bsr) | Bit Shift Right the value in the A register and output it to the ALU Output Register |
| [SET](instructions/set) | Set the Destination register to the value in the next 2 bytes |
| [FNC](instructions/fnc) | Function Call instruction, Stack is incremented, and value in GP1 register is the address of the function to jump to |
| [FNR](instructions/fnr) | Function Call Return instruction, Stack is decremented |

[Instruction Analysis](Instruction_Analysis)