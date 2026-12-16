# Exercise 14. A 0/0 Limit with Trigonometry

## Question

Compute

```math
\lim_{x\to0}\frac{1-\cos x}{x^2}.
```

Justify the result without using l'Hôpital's rule, using a trigonometric identity and the fundamental limit.

## Solution

Angles are measured in radians.

### 1. Identifying the indeterminate form

Direct substitution gives 0/0, so we first transform the expression.

Use the half-angle identity:

```math
1-\cos x=2\sin^2\left(\frac x2\right).
```

Therefore,

```math
\frac{1-\cos x}{x^2}
=
\frac{2\sin^2(x/2)}{x^2}.
```

### 2. Reducing to the fundamental limit

Since x²=4(x/2)², we can write

```math
\frac{2\sin^2(x/2)}{x^2}
=
\frac12
\left(\frac{\sin(x/2)}{x/2}\right)^2.
```

As x tends to zero, x/2 also tends to zero. Thus,

```math
\lim_{x\to0}\frac{\sin(x/2)}{x/2}=1.
```

Consequently,

```math
\boxed{
\lim_{x\to0}\frac{1-\cos x}{x^2}
=
\frac12(1)^2
=
\frac12
}.
```

The identity converts the original expression into a constant multiple of the square of the fundamental sine quotient. No differentiation or l'Hôpital's rule is needed.
