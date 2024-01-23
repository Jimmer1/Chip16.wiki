# Course Outline

This course aims to teach students how the Chip16 architecture works by guiding them through writing basic programs in Chip16 assembly language.

I will outline the Chip16 architecture, teach you how to write programs in both byte-code and assembly, and write a handful of basic programs to learn how each of the various instructions work.

# Chip16 Architecture Specification

### Data Registers

Chip16 has 16 16-bit registers which are denoted r0 ... rF. The rF register also functions as a carry flag for some opcodes.
Each register has an undefined value at the beginning of the program so it is necessary to manually initialise each register with the value you require.

### Memory

Chip16 has 4KB of memory all of which is available to the programmer. There is an additional 12-bit register denoted M which contains a memory address for use with instructions that directly read or write to/from memory.
There is no defined value for memory bytes to have when the program starts. It is necessary to initialise memory before you attempt to read from it otherwise you will encounter bugs in your program.

### Program Stack

Chip16 has an address stack which is used by branching instructions. Each value in the stack is 12-bits wide and the stack can hold 8 values. At the program start, all stack values are undefined.

### Program Counter

Chip16 has a 12-bit program counter which holds the address of the instruction currently being executed. The program counter can be modified by jump and function call instructions. At the start of the program, the program counter is defined to have the value of 0.

### Instruction Format

Chip16 uses a fixed width 16-bit instruction format stored high byte first. This means that the instruction 81E1 is represented as:

81 E1

Note: All values are represented in hexadecimal for consistency.

Some opcodes use this format to encode operands in different ways, here are all of the different ways that opcodes may use this format:

* PXYQ - P and Q indicate the operation and X and Y encode the register operands.
* PXNN - P indicates the operation, X encodes the register operand and NN is a code embedded constant.
* PNNN - P encodes the operation, NNN is a code embedded pointer value.
* PX0Q - P and Q encode the operation, X encodes the register operand.
* PXRR - P and RR encode the operation, X encodes the register operand.

