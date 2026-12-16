# Exercise 1. Dominant Terms in a Sequence

## Question

Compute

```math
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}.
```

Explain why the highest-degree terms determine the result.

## Solution

### 1. Dividing by the highest power of n

The highest power in both the numerator and denominator is n². Dividing every term by n² gives

```math
\frac{4n^2-3n+1}{2n^2+5n-7}
=
\frac{4-\frac3n+\frac1{n^2}}
{2+\frac5n-\frac7{n^2}}.
```

### 2. Taking the limit

As n tends to infinity,

```math
\frac1n\to0,
\qquad
\frac1{n^2}\to0.
```

The numerator tends to 4, and the denominator tends to the nonzero number 2. Therefore,

```math
\boxed{
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}
=\frac42=2
}.
```

### 3. Explaining the dominant terms

Relative to n², the linear and constant terms become negligible. After division by n², their contributions tend to zero.

Consequently, the limiting behavior is determined by the leading terms 4n² and 2n², whose ratio is 2. The lower-degree terms affect individual sequence values but do not change the limit.
