### Motivation

You will note that Chip16 has no in-built capacity to multiply numbers. As a result we will have to write our own routine that takes two numbers held 
in registers and multiplies them together. We need to implement such a routine if we wish to do anything more interesting with the computer than just add or subtract.

### Repeated Addition Method

Given values A,B held in registers r0, r1. The most naive approach would be to simply write a subroutine that adds A to A (B-1) times (So if B=1, A does not change). Example code is given as follows:

```
rep_mul:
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
long_mul: # r0 --> r1 * r2
acr r4, 0x0 # r2 = 0
LOOP_TOP:
snec r0, 0x0 # skip next if r0 == 0
goto LOOP_END
shr r1, 0x1
snec rF, 0x0
add r4, r2
shl r2, 1
goto LOOP_TOP
LOOP_END:
ret
```

Let's compare the performance of these two operations:

TODO: Add performace stats for numbers across the range [0, 2^16)

Next: [[Mathematics - Division]]