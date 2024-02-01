In this course we shall write re-usable code in subroutines so that we can use them elsewhere. This however poses a potential problem, how do we know where a particular subroutine will put data and how do we prevent data being trampled by a subroutine? The answer to this is by creating an arbitrary specification called a calling convention which each programmer abides by. The calling convention specifies which registers belong to the programmer and which belong to the subroutine. It is as follows:

r0, r1, r2, r4, r6, r8, r10, r12, r15 belong to the subroutine, any values held in these registers must be manually saved.
Return values are placed in r0.
Memory Adresses from 0xE00 to 0xFFF may be used by the subroutine for data storage.

r3, r5, r7, r9, r11, r13, r14 belong to the programmer, the subroutine may not modify these registers.