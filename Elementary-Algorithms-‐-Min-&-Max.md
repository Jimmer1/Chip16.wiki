One of the most basic algorithms involves computing the smallest/biggest number of a pair. The definitions of the min/max functions are given below:

$$
min(A, B) = 
  \begin{cases}
    A & \quad \text{if } A \le B\\
    B & \quad \text{else}
  \end{cases}
$$

$$
max(A, B) =
  \begin{cases}
    A & \quad \text{if } A \ge B\\
    B & \quad \text{else}
  \end{cases}
$$

While this may seem trivial, this task requires some clever thinking as Chip16 doesn't directly provide the means to compare two numbers together. This means that we need to figure out how to perform a comparison. Recall the definition of the SUB instruction:

$$
R[X] \to R[X] - R[Y]
$$

$$
R[15] \to noborrow(R[X] - R[Y])
$$

$$ noborrow(A - B) = 
  \begin{cases}
    1 & \quad \text{if } A - B \ge 0\\
    0 & \quad \text{if } A - B < 0
\end{cases} $$

This implies that:

$$ noborrow(A - B) = 
  \begin{cases}
    1 & \quad \text{if } A \ge B\\
    0 & \quad \text{if } A < B
\end{cases} $$

Hence we can implement the min/max functions easily by realising that by our definition of the min and max function; strict ($<$, $>$) and weak ($\le$, $\ge$) inequalities 