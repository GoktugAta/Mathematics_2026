# Exercise 11. An n-th Root

## Question

Compute

```math
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}.
```

Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

## Solution

### 1. Identifying the dominant term

The term 5^n dominates because

```math
\frac{2^n}{5^n}=\left(\frac25\right)^n\to0.
```

Factor 5^n from the expression inside the root:

```math
\sqrt[n]{5^n+2^n}
=
\sqrt[n]{5^n\left(1+\left(\frac25\right)^n\right)}.
```

Therefore,

```math
\sqrt[n]{5^n+2^n}
=
5\left(1+\left(\frac25\right)^n\right)^{1/n}.
```

### 2. Bounding the remaining factor

For every positive integer n,

```math
1\leq1+\left(\frac25\right)^n\leq2.
```

Taking n-th roots gives

```math
1\leq
\left(1+\left(\frac25\right)^n\right)^{1/n}
\leq2^{1/n}.
```

Since

```math
2^{1/n}=e^{(\ln2)/n}\to1,
```

the squeeze theorem gives

```math
\left(1+\left(\frac25\right)^n\right)^{1/n}\to1.
```

Hence,

```math
\boxed{
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}=5
}.
```

### 3. Comparing with polynomial quotients

For a quotient of polynomials, we divide the numerator and denominator by the highest relevant power of n.

Here, the growth is exponential and the expression is inside an n-th root. We factor out the dominant exponential term 5^n, whose n-th root is exactly 5.

The remaining relative contribution, (2/5)^n, tends to zero. Thus, both methods isolate the dominant term, but the algebra is adapted to the form of the expression.
