## 2017 IMO, problem 2

### Problem:
Let $R$ be the set of real numbers. Determine all functions $f : R \rightarrow R$ such that, for
all real numbers $x$ and $y$,
\begin{equation}
    f(f(x)f(y)) + f(x+y) = f(xy).
\end{equation}

### Solution:
1. $(x=0, y=0) \Rightarrow f(f(0)f(0)) = 0$. Denote $c = f(0)f(0)$ then $f(c) = 0$.

1. If $c = 0$, then $(x=x, y=0) \Rightarrow f(f(x)f(0)) + f(x) = f(0)$, which is $f(x) = 0$, therefore $f(x) \equiv 0$. Plugging this back into equation (1), we can see it always holds. Therefore $f(x) \equiv 0$ is a feasible solution for equation (1). In order to find other feasible solutions, we assume $f(0) \ne 0$ hereafter.

1. If $c \ne 1$, denote $d = c/(c-1)$ (therefore $c+d = cd = c^2/(c-1)$), then $(x=c, y=d) \Rightarrow f(f(c)f(d)) + f(c+d) = f(cd)$, which is $f(0) = 0$ and this contradicts with the assumption of $f(0) \ne 0$. Therefore $c = 1$ , $f(1) = 0$, and $f(0)f(0)=1$, which means $f(0)=1$ or $f(0)=-1$. In other words, $f(x) = 0$ has one and only one root (given that $f(0) \ne 0$), which is $x = 1$. As we can see, for any function $f$ satisfying equation (1), $g=-f$ also satisfies it, therefore without loss of generality, we assume $f(0)=1$.

1. $(x=x, y=1) \Rightarrow f(f(x)f(1)) + f(x+1) = f(x)$, which is $f(x+1) = f(x) - 1$. Applying this multiple times, we have $f(x+n) = f(x) - n$ (any integer $n$). Therefore $f(0) = 1$ and $f(n) = 1 - n$ (any integer $n$). In addition, if $f(x) = n$, then $f(x+n) = 0$, thus $f(x) = n$ has only one root, which is $x = 1 - n$.

1. Denote $B = $ { $x: f(x) = 1-x$ }. Currently we know that:
    1. Any integer is in $B$, including $0$ and $1$;
    1. $(x=x, y=0) \Rightarrow f(f(x)f(0)) + f(x) = f(0) \Rightarrow f(f(x)) = 1 - f(x)$, therefore the range of function $f$ is included in $B$;
    1. If $t \in B$, then $f(t) = 1 - t$, we know that range of $f$ is in $B$, therefore $1-t \in B$;
    1. $t \in B \Rightarrow 1-t \in B \Rightarrow f(1-t) = 1 - (1-t) = t$, thus $t$ is in range of $f$. Therefore $B = $ range of $f$.
    1. According to $f(x+1) = f(x) - 1$, if $t \in B$, then $t-1, t+1, t+n \in B$, where $n$ is any integer.

1. Suppose there exist two values $u_0$ and $v_0$ ($u_0 \ne v_0$) such that $f(u_0) = f(v_0)$. According to $f(x+1) = f(x) - 1$ ($\forall x$), $f(u_0-n) = f(v_0-n)$ (for any integer $n$), denote $n_0$ to be an integer such that $u_0-n_0, v_0-n_0 < 0 $ and denote $(u_1, v_1) = (u_0-n_0, v_0-n_0)$. By checking system of equations: $x+y = u_1; xy = v_1-1$, we find its discriminant is $u_1^2-4v_1+4$, which is positive given $v_1<0$. Therefore its root exists and we denote the root as $(x_0, y_0)$. Then $(x=x_0, y=y_0) \Rightarrow f(f(x_0)f(y_0)) + f(x_0+y_0) = f(x_0*y_0)$, which means $f(f(x_0)f(y_0)) + f(u) = f(v-1) \Rightarrow f(f(x_0)f(y_0)) = 1$. We know that $f(x) = 1$ has one and only one solution, which is $x = 0$, therefore we have $f(x_0)f(y_0) = 0 \Rightarrow$ $x_0 = 1$ or $y_0 = 1$. In either case, we can conclude that $v_1 - 1 = u_1 - 1 \Rightarrow u_1 = v_1 \Rightarrow u_0 = v_0$, which is a contradiction. As a conclusion, we know that function $f$ is "distinct-valued".

1. For any real number $x_0$, denote $y_0 = f(x_0)$. We have both $y_0$ and $1-y_0$ belong to $B$. Therefore $f(1-y_0) = 1 - (1-y_0) = y_0$. Given that function $f$ is distinct-valued, we have $x_0 = 1-y_0$, therefore $B$ contains every real number and $f(x) \equiv 1-x$. Plugging this back to equation (1), we can see it always holds. As a conclusion, equation (1) has three and only three feasible solutions: $f(x) \equiv 1-x$, $f(x) \equiv x-1$ and $f(x) \equiv 0$. **End of Solution**