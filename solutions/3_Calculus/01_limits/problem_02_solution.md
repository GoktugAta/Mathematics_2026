# Exercise 2. Different Growth Rates

## Question

Compute

```math
\lim_{n\to\infty}\frac{3n+1}{n^2+4},
\qquad
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}.
```

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

## Solution

### 1. Computing the first limit

Divide the numerator and denominator by n²:

```math
\frac{3n+1}{n^2+4}
=
\frac{\frac3n+\frac1{n^2}}
{1+\frac4{n^2}}.
```

The numerator tends to zero, while the denominator tends to 1. Thus,

```math
\boxed{
\lim_{n\to\infty}\frac{3n+1}{n^2+4}=0
}.
```

The denominator has degree 2, which is greater than the numerator's degree 1. It therefore grows faster.

### 2. Computing the second limit

Divide the numerator and denominator by n²:

```math
\frac{2n^3-n}{5n^2+1}
=
\frac{2n-\frac1n}{5+\frac1{n^2}}.
```

The numerator tends to positive infinity, while the denominator tends to the positive number 5. Therefore,

```math
\boxed{
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}=+\infty
}.
```

More explicitly, we can write

```math
\frac{2n^3-n}{5n^2+1}
=
n\frac{2-\frac1{n^2}}{5+\frac1{n^2}}.
```

The fraction tends to 2/5, so the expression grows like (2/5)n and is unbounded above.

### 3. General observation

Let P and Q be nonzero polynomials with degrees p and q and leading coefficients a and b. For large positive n, their ratio behaves like

```math
\frac{P(n)}{Q(n)}
\sim
\frac ab n^{p-q}.
```

Here, the symbol ∼ means that the ratio of the two expressions tends to 1.

Therefore:

| Degree comparison | Limit as n tends to positive infinity |
|---|---|
| p<q | 0 |
| p=q | a/b |
| p>q and a/b>0 | +∞ |
| p>q and a/b<0 | −∞ |

The first example tends to zero because the denominator has the higher degree. The second grows without bound because the numerator has the higher degree and the leading coefficients are positive.
