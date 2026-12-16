# Exercise 13. Fundamental Trigonometric Limit

## Question

Using

```math
\lim_{x\to0}\frac{\sin x}{x}=1,
```

compute

```math
\lim_{x\to0}\frac{\sin5x}{x},
\qquad
\lim_{x\to0}\frac{\sin2x}{\sin3x}.
```

In each case, show how you reduce the expression to the fundamental limit.

## Solution

Angles are measured in radians.

### 1. Computing the first limit

Introduce the matching denominator 5x:

```math
\frac{\sin5x}{x}
=5\frac{\sin5x}{5x}.
```

As x tends to zero, 5x also tends to zero. Therefore, the fundamental limit gives

```math
\lim_{x\to0}\frac{\sin5x}{5x}=1.
```

Hence,

```math
\boxed{\lim_{x\to0}\frac{\sin5x}{x}=5}.
```

### 2. Computing the second limit

For sufficiently small nonzero x, rewrite the expression as

```math
\frac{\sin2x}{\sin3x}
=
\frac23
\frac{\frac{\sin2x}{2x}}
{\frac{\sin3x}{3x}}.
```

Since both 2x and 3x tend to zero,

```math
\frac{\sin2x}{2x}\to1,
\qquad
\frac{\sin3x}{3x}\to1.
```

The denominator of the transformed quotient tends to the nonzero number 1. Therefore,

```math
\boxed{
\lim_{x\to0}\frac{\sin2x}{\sin3x}
=\frac23\frac11
=\frac23
}.
```

Both calculations work by matching each sine argument with the same expression in its denominator.
