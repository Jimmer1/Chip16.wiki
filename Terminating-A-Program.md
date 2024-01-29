When your program reaches the end of the code, you want a way to stop the computer from executing more instructions that might be gibberish. This is done by the HALT instruction:

Mnemonic - Opcode - Description
* HALT - 0000 - Terminates the Program.

The use of this Opcode is shown below:

HALT
```
code = [
    0x60, 0x01, # acr r0, 0x01 # r0 = 1
    0x80, 0x04, # add r0, r0   # r0 += r0
    0x00, 0x00  # halt         # program stops
]
```

This concludes the content of this course. Next I recommend you try your hand at some exercises to ensure you have fully understood the material.

Next: [[Beginner ‐ Exercises]]