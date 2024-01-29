Occasionally a programmer may require the use of a random number generator. Chip16 has a single instruction that generates random numbers:

Mnemonic - Opcode - Description
* BAR - CXNN - Generates a random number in the range 0 <= randint < 256, applies a bitwise and of that number with 8-bit value NN and stores that value in register X.

This is demonstrated below:

BAR
```python
code = [
    0xC0, 0xFF # bar r0, 0xFF # r0 = randint(0, 255) & 0xFF
]
```

While of limited utility to some, this instruction may prove useful.

Next: [[Using Devices]]