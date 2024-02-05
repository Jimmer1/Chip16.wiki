### Motivation

You will note that Chip16 has no in-built capacity to multiply numbers. As a result we will have to write our own routine that takes two numbers held 
in registers and multiplies them together. We need to implement such a routine if we wish to do anything more interesting with the computer than just add or subtract.

### Repeated Addition Method

Given values A,B held in registers r0, r1. The most naive approach would be to simply write a subroutine that adds A to A (B-1) times (So if B=1, A does not change). Example code is given as follows:

```
mul:
    ar r4, r0
loop_top:
    sbc r1, 0x1
    snec r1, 0
    goto end
    add r0, r4
    goto loop_top:
end:
    ret
```

While this is a perfectly workable routine, there is a single glaring issue which is that the time taken to execute this routine scales linearly with the value of B. For a multiplication routine which may get called hundreds if not thousands of times during the course of a program, this is decidedly suboptimal but may be useful if we only wish to multiply small numbers together.

### Binary Long Multiplication Method

To improve the speed of such an operation, we use binary long multiplication. The basic idea is to do long multiplication like one would do in base 10 but in base 2 instead. The Wikipedia article [[Binary Multiplier | https://en.wikipedia.org/wiki/Binary_multiplier]] explains this concept well.

This is implemented below:

```
mul:
acr r2, 0x0 # total = 0
acr r3, 0x0 # r3 = 0
LOOP_TOP:
snec r3, 0x10 # skip next if r3 == 16
goto LOOP_END
shr r0, 0x1
snec rF, 0x0
add r2, r1
shl r1, 1
adc r3, 0x1
goto LOOP_TOP
LOOP_END:
ret
```

While this multiplication takes constant time and thus is more efficient for larger inputs than the first algorithm shown. It is considerably slower for smaller inputs and the code is much larger than the very naive approach.

Rather than throwing this code out and using a different algorithm, we may instead make an intelligent observation to reduce its runtime. This being that the algorithm may stop when the routine has reached the highest order bit in the largest operand.

