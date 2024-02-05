You will note that Chip16 has no in-built capacity to multiply numbers. As a result we will have to write our own routine that takes two numbers held in registers and multiplies them together.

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

While this is a perfectly workable routine, there is a single glaring issue which is that the time taken to execute this routine scales linearly with the value of B. For a multiplication routine which may get called hundreds if not thousands of times during the course of a program, this is decidedly suboptimal.

To improve the speed of such an operation, we use binary long multiplication.<sup></sup>
