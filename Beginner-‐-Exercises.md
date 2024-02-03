Here are a selection of exercises which rely only on the content of this course.

### Hand Assembly Exercises:

Throughout this course, I have written programs in an assembly language alongside the byte-code but provided no assembler to compile these programs. This is deliberate. Back in the early days of computing it was commonplace for programmers to write their programs on paper in assembly language then compile it into machine code by hand. As practice, compile the following Chip16 assembly language snippets by hand.

1)
```
acr r0, 0x1
ar r1, r0
add r0, r1
adc r0, 0x2
halt
```

2)
```
bar r10, 0xFF
acr r11, 0xDA
sub r11, r10
rsub r10, r11
halt
```

3)
```
goto prog_start
inc:
    adc r1, 0x1
    ret
prog_start:
    acr r1, 0x10
    call inc
    acr r2, 0xBA
    or r1, r2
    halt
```

Next - [[Beginner ‐ Exercise Solutions]]