# Problem 6. A Logarithmic Function

## Question

Analyze the domain, zero, and monotonicity of

```math
f(x)=\ln x-x+1.
```

Explain why the analysis must begin with the domain.

## Solution

### 1. Domain

The logarithm requires x>0. Therefore,

```math
\boxed{D_f=(0,\infty)}.
```

We must establish the domain first because only points in this interval can be considered when finding zeros, derivative signs, or extrema.

### 2. Derivative and monotonicity

```math
f'(x)=\frac1x-1=\frac{1-x}{x}.
```

Since x>0, the denominator is positive.

| Interval | Sign of f'(x) | Behavior |
|---|---|---|
| (0,1) | Positive | Increasing |
| (1,∞) | Negative | Decreasing |

The function has a unique global maximum at x=1:

```math
f(1)=\ln1-1+1=0.
```

### 3. Finding the zero

Since the function increases strictly to its maximum value 0 and decreases strictly afterward,

```math
\boxed{x=1\text{ is the only zero}}.
```

For all other points in the domain, f(x)<0.

### 4. End behavior

```math
\lim_{x\to0^+}f(x)=-\infty,
\qquad
\lim_{x\to\infty}f(x)=-\infty.
```

For the second limit, ln x grows more slowly than x, so the term −x dominates.

The graph rises from negative infinity to (1,0), touches the x-axis there with a horizontal tangent, and then decreases toward negative infinity.
