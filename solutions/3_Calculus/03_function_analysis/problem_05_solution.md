# Problem 5. An Exponential Function with a Maximum

## Question

Analyze the monotonicity and extrema of

```math
f(x)=xe^{-x}.
```

Also examine the behavior as x tends to positive infinity and explain how the limit affects the shape of the graph on the right-hand side.

## Solution

### 1. Finding the derivative

The domain is all real numbers.

Using the product and chain rules:

```math
f'(x)=e^{-x}-xe^{-x}
=e^{-x}(1-x).
```

Since e^(−x)>0, the derivative has the sign of 1−x.

### 2. Monotonicity and maximum

| Interval | Sign of f'(x) | Behavior |
|---|---|---|
| (-∞,1) | Positive | Increasing |
| (1,∞) | Negative | Decreasing |

Thus, the unique critical point gives a global maximum:

```math
\boxed{f(1)=\frac1e,\qquad \text{maximum at }\left(1,\frac1e\right)}.
```

There is no minimum because f(x) tends to negative infinity as x tends to negative infinity.

### 3. Behavior at positive infinity

Write

```math
f(x)=\frac{x}{e^x}.
```

The exponential grows faster than x. For example, for x>0, the exponential series gives e^x≥x²/2, so

```math
0<\frac{x}{e^x}\leq\frac2x.
```

By the squeeze theorem,

```math
\boxed{\lim_{x\to\infty}xe^{-x}=0}.
```

### 4. Shape of the graph

The graph crosses the origin, increases to (1,1/e), and then decreases while remaining positive for x>1.

On the right, it approaches the horizontal asymptote y=0 from above without reaching it at any finite positive x.
