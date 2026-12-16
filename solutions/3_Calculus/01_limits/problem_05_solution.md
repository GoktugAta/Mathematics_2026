# Exercise 5. The Classical Limit Leading to the Number e

## Question

Compute

```math
\lim_{n\to\infty}\left(1+\frac1n\right)^n.
```

Calculate several values for increasing n and compare the observed behavior with the value of the limit.

Explain why a few values do not constitute a proof.

## Solution

### 1. Identifying the classical limit

This is the classical sequence defining the number e:

```math
\boxed{\lim_{n\to\infty}\left(1+\frac1n\right)^n=e}.
```

Its approximate value is

```math
e\approx2.718281828.
```

Although the base tends to 1, the exponent grows without bound. Therefore, we cannot obtain the limit by simply replacing the base with 1.

### 2. Calculating several values

Let

```math
a_n=\left(1+\frac1n\right)^n.
```

The following values are rounded to six decimal places:

| n | a_n |
|---|---|
| 1 | 2.000000 |
| 2 | 2.250000 |
| 5 | 2.488320 |
| 10 | 2.593742 |
| 100 | 2.704814 |
| 1000 | 2.716924 |

The calculated values increase and approach e from below, in agreement with the classical limit.

### 3. An analytic justification

Using the natural logarithm, the standard inequality

```math
\frac{t}{1+t}\leq\ln(1+t)\leq t,
\qquad t>0,
```

with t=1/n gives

```math
\frac1{n+1}
\leq\ln\left(1+\frac1n\right)
\leq\frac1n.
```

Multiplying by n:

```math
\frac n{n+1}
\leq n\ln\left(1+\frac1n\right)
\leq1.
```

Both bounds tend to 1. Therefore, by the squeeze theorem,

```math
\ln a_n
=n\ln\left(1+\frac1n\right)\to1.
```

By continuity of the exponential function,

```math
a_n\to e^1=e.
```

### 4. Why numerical values are not a proof

A finite table describes only finitely many terms. It cannot establish what happens for every sufficiently large n.

Convergence requires that the terms remain arbitrarily close to the limit once n is large enough. The analytic argument establishes this limiting behavior, while the table only illustrates it.
