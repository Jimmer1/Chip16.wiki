As part of the definition of a computer, the computer must have the ability to make decisions. This is accomplished by a handful of instructions that skip the next instruction if a condition is met. This enables you to write self terminating loops, conditional operations and other more useful constructs.

There are 4 instructions that perform a conditional skip:

Mnemonic - Opcode - Description  
* SNEC - 3XNN - Skips the next instruction if register X == 8-bit constant NN.
* SNUEC - 4XNN - Skips the next instruction if register X != 8-bit constant NN.
* SNE - 5XY0 - Skips the next instruction if register X == register Y.
* SNUE - 9XY0 - Skips the next instruction if register X != register Y.

I shall demonstrate their use as follows:

SNEC
```python
code = [
    0x60, 0x11, # acr r0, 0x11  # r0 = 0x12
    0x30, 0x12, # snec r0, 0x12 # skip next if r0 == 0x12
    0x60, 0x13, # acr r0, 0x13  # r0 = 0x13 // This instruction isn't executed.
    0x80, 0x04, # add r0, r0    # r0 += r0  // execution resumes here.
]
```

SNUEC
```python
code = [
    0x60, 0x12, # acr r0, 0x12   # r0 = 0x12
    0x40, 0x11, # snuec r0, 0x11 # skip next if r0 != 0x11
    0x60, 0x13, # acr r0, 0x13   # r0 = 0x13 // this instruction isn't executed.
    0x80, 0x04, # add r0, r0     # r0 += r0  // execution resumes here.
]
```

SNE
```python
code = [
    0x60, 0x12, # acr r0, 0x12 # r0 = 0x12
    0x61, 0x12, # acr r1, 0x12 # r1 = 0x12
    0x50, 0x10, # sne r0, r1   # skip next if r0 == r1
    0x80, 0x14, # add r0, r1   # r0 += r1 // this instruction is skipped.
    0x80, 0x15, # sub r0, r1   # r0 -= r1 // execution resumes here.
]
```

SNUE
```python
code = [
    0x60, 0x12, # acr r0, 0x12 # r0 = 0x12
    0x61, 0x13, # acr r1, 0x13 # r1 = 0x13
    0x50, 0x10, # snue r0, r1  # skip next if r0 != r1
    0x80, 0x14, # add r0, r1   # r0 += r1 // this instruction is skipped.
    0x80, 0x15, # sub r0, r1   # r0 -= r1 // execution resumes here.
]
```

It is a common practice to have a skip instruction directly before a jump instruction, as this lets you implement a common while loop.

Next Page: [[Subroutines]]