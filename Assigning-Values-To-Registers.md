Your most basic and flexible data storage comes in the form of the register. Registers are what the CPU uses to hold data that it needs fast access to, and for data that the programmer wishes to use for some form of computation as Chip16 doesn't support direct memory operands.

The most basic register operations are:
* Copying a 16-bit value from one register to another
* Setting a register to a 8-bit value.

These operations are encoded by the following two opcodes:

* AR - 