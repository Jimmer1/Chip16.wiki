# Course Outline

This course aims to teach students how the Chip16 architecture works by guiding them through writing basic programs in Chip16 assembly language.

I will outline the Chip16 architecture, teach you how to write programs in both byte-code and assembly, and write a handful of basic programs to learn how each of the various instructions work.

# Architectural Overview

### How to Write Opcodes

Chip64 uses a fixed width 16-bit instruction format stored high order byte first. This means that the instruction 81E1 is represented as follows:

instruction =  [0x81, 0xE1]

You will see opcodes written in the following formats in the following documentation, all values are in hexadecimal representation:

PXYQ - P and Q indicate the operation and X and Y encode the register operands.
PXNN - P indicates the operation, X encodes the register operand and NN is a code embedded constant.
PNNN - P encodes the operation, NNN is a code embedded pointer value,
PX0Q - P and Q encode the operation, X encodes the register operand.
PXRR - P and RR encode the operation, X encodes the register operand.