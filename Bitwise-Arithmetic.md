Given the binary nature of computers, it is helpful to have instructions that allow you to work with register values in their binary representation.

Bitwise operations treat the 16-bit registers as a string of 1s and 0s and perform an operation on each individual bit in the operands in turn.

A logical or takes two binary digits and returns 1 if either value is 1 and 0 otherwise.
A logical and takes two binary digits and returns 1 if and only if both values are 1 and 0 otherwise.
A logical xor takes two binary digits and returns 1 if one value is 1 and 0 if neither of them are 1 or both of them are 1.
A logical not takes a single binary digit and returns 1 if the digit is 0 and 0 if the digit is 1.

These operations are done for every single bit of the 16-bit register operands.

Chip16 has 6 instructions with which to perform bitwise arithmetic which are as follows:

Mnemonic - Opcode - Description
OR - 8XY1 - Computes the logical or of register X and register Y and stores the result in register X.
AND - 8XY2 - Computes the logical and of register X and register Y and stores the result in register X.
XOR - 8XY3 - Computes the logical xor of register X and register Y and stores the result in register X.
NOT - 8XXF - Computes the logical not of register X and stores the result in register X.

Shift Instructions:

Shift instructions move every single bit in the register operand either to the left or right by a specified number of places. This naturally leads to bits being shifted in and shifted out. Shifted in bits have the value of 0 in our case as all , this is shown below using 4 bit values for convenience:

1111


SHR - 8XY6
SHL - 8XYE