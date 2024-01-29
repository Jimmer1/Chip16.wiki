Like in high level programming languages, it can be useful for reducing code size if you can re-use a block of code in multiple places in the program. It is for this reason that Chip16 exposes 3 instructions for using subroutines.

These are:

Mnemonic - Opcode - Description
* CALL - 2NNN - Pushes PC onto the call stack, sets PC to NNN and resumes execution from there. 
* RET - 01EE - Sets PC to the value at the top of the call stack then pushes the stack.
* CALLR - EX1C - Calls the subroutine at the address helf in the lower 12-bits of register X.

I shall demonstrate the use of these instructions below:

CALL & RET
```python 
code = [
    0x20, 0xFF, # call 0xFF # PC = 0xFF
    0x60, 0x00, # acr r0, 0 # r0 = 0
    # .
    # .
    # .
    # $0xFF
    0x80, 0x14, # add r0, r1 # r0 += r1
    0x01, 0xEE   # ret        # pc = call_stack.top(); call_stack.pop()
]
```

CALLR
```python
code = [
   # $0
   0x60, 0x06, # acr r0, 2    # r0 = 6
   # $2
   0xE0, 0x1C, # callr r0     # PC = r0
   # $4
   0x70, 0x00, # adc r0, 0    # r0 += 0
   # $6
   0x70, 0x24, # add r0, 0x24 # r0 += 0x24
   0x01, 0xEE  # ret          # return
] 
```

Next: [[Using Memory]]