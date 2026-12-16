# Problem 10. Complete Function Analysis

## Question

Perform a complete analysis of

```math
f(x)=\frac{x}{x^2+1}.
```

Include the domain, symmetry, zeros, limits, monotonicity, extrema, and convexity. Finally, produce a sketch based only on this information.

## Solution

### 1. Domain, symmetry, and zero

Since x²+1>0 for all real x,

```math
D_f=\mathbb{R}.
```

Also,

```math
f(-x)=-f(x),
```

so the function is odd and the graph is symmetric about the origin.

Its only zero is x=0. The function is negative for x<0 and positive for x>0.

### 2. Limits and asymptotes

Dividing by x² gives

```math
f(x)=\frac{1/x}{1+1/x^2}.
```

Therefore,

```math
\lim_{x\to-\infty}f(x)=0,
\qquad
\lim_{x\to\infty}f(x)=0.
```

The graph approaches zero from below on the left and from above on the right.

The horizontal asymptote is y=0. There are no vertical asymptotes because the denominator never vanishes.

### 3. First derivative and monotonicity

```math
f'(x)=\frac{1-x^2}{(x^2+1)^2}.
```

The denominator is positive, so:

| Interval | Sign of f'(x) | Behavior |
|---|---|---|
| (-∞,-1) | Negative | Decreasing |
| (-1,1) | Positive | Increasing |
| (1,∞) | Negative | Decreasing |

Therefore,

```math
\boxed{\text{Global minimum at }\left(-1,-\frac12\right)},
```

```math
\boxed{\text{Global maximum at }\left(1,\frac12\right)}.
```

These are also local extrema. The range is [−1/2,1/2].

### 4. Second derivative and curvature

Differentiating again gives

```math
f''(x)=\frac{2x(x^2-3)}{(x^2+1)^3}.
```

The possible inflection numbers are −√3, 0, and √3.

| Interval | Sign of f''(x) | Curvature |
|---|---|---|
| (-∞,-√3) | Negative | Concave down |
| (-√3,0) | Positive | Convex, or concave up |
| (0,√3) | Negative | Concave down |
| (√3,∞) | Positive | Convex, or concave up |

The sign changes at all three points. Therefore, the inflection points are

```math
\boxed{
\left(-\sqrt3,-\frac{\sqrt3}{4}\right),
\quad (0,0),
\quad
\left(\sqrt3,\frac{\sqrt3}{4}\right)
}.
```

### 5. Sketch

Starting from the far left, the graph approaches y=0 from below and decreases to (−1,−1/2). It then increases through the origin to (1,1/2), after which it decreases toward y=0 from above.

Mark the two extrema and three inflection points. Draw the curve with the curvature indicated in the table and preserve its symmetry about the origin.
