## 2017 IMO, problem 2

### Problem:
Let $R$ be the set of real numbers. Determine all functions $f : R \rightarrow R$ such that, for
all real numbers $x$ and $y$,
\befin{equation}
    f(f(x)f(y)) + f(x+y) = f(xy). \ \ \ (*)
\end{equation}

### Solution:
1. $(x=0, y=0) \Rightarrow f(f(0)f(0)) = 0$. Denote $c = f(0)f(0)$, and $f(c) = 0$.
2. If $c = 0 $, then for any $t$, $(x=t, y=0) \Rightarrow f(f(t)f(0)) + f(t) = f(0)$, which is $f(t) = 0$, therefore $f \equiv 0$. Plug this back into equation (*), it always holds. Therefore $f \equiv 0$ is a feasible solution for $f$, and to find other solutions, we assume $c \ne 0$ and $f(0) \ne 0$ hereafter.
3. If $c \ne 1$, denote $d = c/(c-1)$ (therefore $c+d = cd = c^2/(c-1)$), then $(x=c, y=d) \Rightarrow f(f(c)f(d)) + f(c+d) = f(cd)$, which is $f(0) = 0$ and this contradicts with the assumption of $f(0) \ne 0$. Therefore $c = 1$ and $f(1) = 0$.