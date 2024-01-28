# Course Outline

This course aims to teach students how the Chip16 architecture works by guiding them through writing basic programs in Chip16 assembly language.

I will: outline the Chip16 architecture, teach you how to write programs in byte-code and execute those programs, and write a handful of basic programs to learn how each of the various instructions work.

# Executing Chip16 Programs

For the time being we will write programs in byte-code in a Python list and create a Chip16 object to execute the program directly. This is the easiest way to get a program running. We will cover writing a program in a text file and executing it later.

This is demonstrated below:

```python
import chip16

code = [
    0x60, 0x01, # acr r0, 1  # r0 = 1
    0x61, 0x02, # acr r1, 2  # r1 = 2
    0x80, 0x14, # add r0, r1 # r0 += r1
]

c16 = chip16.Chip16(code)
c16.execute()
```

To start with, all programs will be shown as above; with byte-code in a list with accompanying comments which firstly show the assembly language equivalent and secondly a high level representation to better illustrate what is happening.

Next Page:
[Chip16_Architecture](Chip16 Architecture)
Chip16 Architecture
[Beginner](Beginner)