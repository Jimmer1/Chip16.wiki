# Note This document is not meant for use, it is a copy of the old Chip64 documentation which forms the basis of the new documentation.


# Chip16

### Motivation

I wrote this virtual machine as a tool to facilitate learning low level programming techniques while having an easy to learn instruction set. I also valued the ability to let students have a look at how the virtual machine converts machine code into computation. It is for this reason that Python was an excellent choice of programming language as its very high level programming paradigm means that the unnecessary details can be abstracted away and this let me focus on the parts of the program that I wanted to draw attention to as opposed to bogging down students in pointer syntax or other clutter.

### How to call and return from subroutines.

There are two opcodes for calling and returning from subroutines:

Mnemonic - Opcode


CALL calls the subroutine at address NNN, CALL pushes the code pointer onto the top of the stack then sets the code pointer to NNN.

CALLR calls the subroutine at address rX.

RET returns from the current current subroutine. This instruction sets the code pointer to the to value held at the top of the call stack then pops the call stack.

These opcodes are demonstrated below:

```python 
code = [
    0x20, 0xFF, # calls the instruction at $0xFF.
    0xD0, 0,    # print register 0
    # .
    # .
    # .
    # $0xFF
    0x80, 0x10, # register[0] += register[1]
    0x1, 0xEE   # returns from the subroutine
]
```

### Using Devices.

A key feature of the Chip16 VM is the ability to use Devices. Devices are modular extensions to the Chip16 architecture which
implement additional functionality to enable the user to write more complex programs.
This is the basic interface, what each operation does is defined by the device itself.

Any given instance of the Chip16 VM can support a maximum of 16 devices.
A number of standard devices are provided. They are as follows:
    - ConsoleIO Device:
        A device to allow the programmer to accept user input and output through the terminal.
        The read operation reads n bytes from the console in the format specified by the format code.
        The write operation prints the range of bytes to the console in a big endian format in the format specified by the format code.
        The set pointer operation sets the format code to the value held in rF.
        The get pointer operation stores the format code in rF.
        The format code sets i/o to be either textual if it's 0 and hexadecimal if it's 1.
        The ConsoleIO Device is available by default at index 0.
    - Memory Extension Device:
        A device to allow the VM to have access to an extra 64k of memory.
    - Rom Device:
        Allows the programmer to read data from the file rom.crm up to a limit of 64k, cannot write to that file.
    - Floating Point Device:
        Implements 32 bit floating point arithmetic.

There are 4 opcodes for interacting with Devices:

Mnemonic - Opcode  
WRITE - DXNN  
READ - FXNN  
DPS - 0xEX00  
DPG - 0xEX01  

WRB writes NN bytes to Device X from the memory pointed to by memory_ptr.
RDB reads NN bytes from Device X to the memory pointed to by memory_ptr.
DPS - sets Device X's pointer to the value held in rF.
DPG - sets rF to Device X's internal pointer.

### How to input and output from the console.

Using the console I/O Device shall be demonstrated below:

We shall print the value held in register 0 in hex.

```python
code = [
    0xAA, 0xBC # memory_ptr = 0xABC
    0xE0, 0x55 # *memory_ptr = r0
    0xE0, 0x00 # set console to format in hex
    0xD0, 0x02 # print the two bytes representing r0
]
```

### How to generate random numbers

### How to terminate a program

Upon encountering a 0000 opcode, the program will terminate. This opcode is represented by the HALT mnemonic.

### Illegal Opcodes

If an opcode is encountered which isn't does not encode a valid instruction, then an alert is raised.
The VM will continue execution as normal but the alert flag is raised.

## Explanation

### Chip64 Architectural Specification

The architecture is detailed below:

 - 16 16-bit registers
 - 1 12-bit program counter
 - 1 12-bit memory pointer
 - 4096 byte address space
 - call stack of 12-bit addressses with a depth of a minimum of 16 addresses.

The initial values that all registers and memory bytes take is unspecified, therefore one should not reply on the emulator to zero these data
for maximum portability.

Program execution begins from memory address 0, therefore if one wants to place subroutines at the beginning of the address space then the programmer is mandated to make the initial instruction and unconditional jump to the address where your main code begins.

### Value Signedness

All register and address space values are unsigned.

### Carry and Borrow

In the addition and subtraction instructions, the terms carry and borrow were defined.

Carry is defined as being when two given addition operands give a result that is too large to fit in a register.
For example, if I try to evaluate 0xFF + 0xFF in 8-bit arithmetic. then the result given is 0x1FE, which is too large to fit in an 8-bit register.
To indicate this to the programmer, a carry flag is set, in this case it is registers[0xF]. And the truncated 8-bit value 0xFE is given as the result of the addition.

Borrow is defined similarly as when two given subtraction operands give a result that is too small to fit in a register.
For example, if I try to evaluate 0 - 1 in 8 bit arithmetic. This is outside the range 0 - 0xFF so the value wraps around to the value 0xFF and so this needs to be indicated by a borrow flag.

## References

### List of functionality

This software exposes the `Chip64` object through which the user interacts with the system through the `Chip64::execute()` function.

Due to `Python`'s object oriententation model, there are a litany of internal implementation methods which are also exposed.
These methods should not be relied upon, nor should any code depend on any undocumented behaviour of the library.

### Bibliography

The wikipedia page on the Chip8 virtual machine can be useful background reading:  
https://en.wikipedia.org/wiki/CHIP-8

The design of the SHR and SHL opcodes is heavily based on the SHR/SHL opcodes from the x86 instruction set. More information can be found here:  
https://c9x.me/x86/html/file_module_x86_id_285.html