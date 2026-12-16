# Exercise 6. From a Sequence to a Function — Limit at Infinity

## Question

Compute

```math
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}.
```

Compare the method with Exercise 1. Explain what changes when moving from n to a real variable x, and what stays the same.

## Solution

### 1. Dividing by the highest power

The numerator and denominator both have degree 2. Divide every term by x²:

```math
\frac{3x^2-x+1}{5x^2+4x-2}
=
\frac{3-\frac1x+\frac1{x^2}}
{5+\frac4x-\frac2{x^2}}.
```

This transformation is valid for nonzero x, including all sufficiently large positive x.

### 2. Taking the limit

As x tends to positive infinity,

```math
\frac1x\to0,
\qquad
\frac1{x^2}\to0.
```

The numerator tends to 3, while the denominator tends to the nonzero number 5. Therefore,

```math
\boxed{
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}
=\frac35
}.
```

### 3. Comparing with Exercise 1

In Exercise 1, we divided the numerator and denominator by n². Here, we divide by x².

The algebraic method is unchanged: lower-degree terms vanish after division by the highest power, leaving the ratio of the leading coefficients.

### 4. What changes for a real variable

A sequence is evaluated at positive integer indices n. A function of x can be evaluated at any real number in its domain.

Therefore, the function limit must describe the behavior for all sufficiently large real x, not only integer values.

In this problem, the same argument works for real x because 1/x and 1/x² tend to zero as x increases without bound. The denominator also stays nonzero for all sufficiently large x because the normalized denominator tends to 5.
