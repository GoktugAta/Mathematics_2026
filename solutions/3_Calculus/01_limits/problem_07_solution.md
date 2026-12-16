# Exercise 7. Limit at a Point and Canceling a Factor

## Question

Compute

```math
\lim_{x\to3}\frac{x^2-4x+3}{x-3}.
```

Explain why the value of the function at x=3 is not needed to compute the limit.

## Solution

### 1. Factoring the numerator

Direct substitution gives the indeterminate form 0/0. Factor the numerator:

```math
x^2-4x+3=(x-1)(x-3).
```

Therefore, for x≠3,

```math
\frac{x^2-4x+3}{x-3}
=\frac{(x-1)(x-3)}{x-3}
=x-1.
```

Canceling the factor is valid only when x≠3.

### 2. Computing the limit

The simplified expression is continuous at x=3, so

```math
\boxed{
\lim_{x\to3}\frac{x^2-4x+3}{x-3}
=\lim_{x\to3}(x-1)
=2
}.
```

### 3. Why the function value is unnecessary

A limit describes the behavior of a function as x approaches a point, without requiring x to equal that point.

The original function is undefined at x=3, but it agrees with x-1 at every nearby point where x≠3. Therefore, its values approach 2 from both sides.

Its graph is the line y=x-1 with a hole at (3,2). Assigning any value to the function at x=3 would not change the limit. Assigning the value 2 would make the extended function continuous there.
