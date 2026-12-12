# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Thin-side Cauchy corner law with uniform relative error

## Original statement

    Prove that the corner is trace class and that the leading term is $E_0=\sqrt{r\arctan s}$ with the uniform bound
    $$\left|\frac{\|C_{a,L,R}\|_1}{E_0}-1\right|\le\frac{r}{\sqrt{3}(1-r)}.$$
    The bound is to hold for all $s\ge r$, including $s=\infty$.

## Source or original work

    loning, Trureturing Books, issue 10057, 2026. Second checklist item, the thin-side leading term and its uniform explicit relative error.

## Definitions and assumptions

    Let $a>0$ and $L,R\in[0,\infty]$ with $m=\min(L,R)<\infty$ and $M=\max(L,R)$. Use complex Lebesgue $L^2$ spaces on the open intervals, with $L^2(0,0)=\{0\}$. Let $C_{a,L,R}\colon L^2(0,R)\to L^2(0,L)$ be the integral operator with kernel $[a-i(u+v)]^{-1}$. Write $\|\cdot\|_1$ for the full trace norm. The kernel may be extended by zero to the full real line. Put $r=m/a$ and $s=M/a$. Assume $0<r\le 1/2$ and use $\arctan(\infty)=\pi/2$.
