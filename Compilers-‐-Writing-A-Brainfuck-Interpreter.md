Brainfuck is an abstract implementation of a Turing machine, the most basic theoretical computational device possible. We shall implement an intepreter for this esoteric programming language here.

Brainfuck consists of 8 commands:

* $+$ - Increments the currently pointed to cell.
* $-$ - Decrements the currently pointed to cell.
* $>$ - Moves the tape reader one cell to the right.
* $<$ - Moves the tape reader one cell to the left.
* . - Outputs the content of the currently pointed to cell to console.
* , - Reads a value from the console and stores it in the currently pointed to cell.
* [ - Pushes the current cell position onto the call stack then begins looping.
* ] - Ends the loop if the current cell value is 0.