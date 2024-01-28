A computer needs to be able to move from one part of the program to another. This enables repetition of a code block, it would get dreadfully tedious to write the same block of code over and over again. There are 2 opcodes for unconditional jumps, these are:

Mnemonic - Opcode - Description
* GOTO - 1NNN - Set PC to NNN, program jumps to address NNN and resumes execution from there.
* CPAC - BNNN - Set PC to r0 + NNN, program jumps to r0 + NNN and resumes execution from there.

These opcodes are demonstrated below:

_In these examples, the memory address of each opcode is particularly important so I have commented the address of each opcode before the opcode._

GOTO
```python
code = [
    # $0
    0x10, 0x04, # goto $4 # PC = 4
    # $2
    0x70, 0x00, # adc r0, 0 # r0 += 0
    # $4
    0x70, 0x01, # adc r0, 1 # r0 += 1
]
```

CPAC
```python
code = [
    # $0
    0x60, 0x02, # acr r0, 2 # r0 = 2
    # $2
    0xB0, 0x04, # cpac 0x4 # PC = r0 + 0x4
    # $4
    0x70, 0x00, # adc r0, 0 # r0 += 0
    # $6
    0x70, 0x01, # adc r0, 1 # r0 += 1
]
```

Unconditional jumps are a powerful tool but misuse, for example jumping into the middle of an opcode or writing a program that changes its own code, can lead to some very tricky bugs to work out.

Next: [[Conditional Skips]]