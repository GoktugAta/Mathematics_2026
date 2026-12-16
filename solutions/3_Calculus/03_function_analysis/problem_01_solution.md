# Problem 1. A Cubic Polynomial

## Question

Analyze the monotonicity and extrema of

```math
f(x)=x^3-3x^2+2.
```

Sketch the graph based on the results and mark the critical points.

## Solution

### 1. Finding the critical points

The function is defined and differentiable for every real x.

Its derivative is

```math
f'(x)=3x^2-6x=3x(x-2).
```

Setting the derivative equal to zero gives

```math
3x(x-2)=0,
```

so the critical numbers are x=0 and x=2.

### 2. Analyzing the derivative sign

| Interval | Sign of x | Sign of x−2 | Sign of f'(x) | Behavior |
|---|---|---|---|---|
| x<0 | Negative | Negative | Positive | Increasing |
| 0<x<2 | Positive | Negative | Negative | Decreasing |
| x>2 | Positive | Positive | Positive | Increasing |

Therefore, f is strictly increasing on (-∞,0) and (2,∞), and strictly decreasing on (0,2).

### 3. Classifying the extrema

At x=0, the derivative changes from positive to negative. Therefore, there is a local maximum:

```math
f(0)=2,
\qquad
\boxed{(0,2)\text{ is a local maximum}}.
```

At x=2, the derivative changes from negative to positive. Therefore, there is a local minimum:

```math
f(2)=8-12+2=-2,
\qquad
\boxed{(2,-2)\text{ is a local minimum}}.
```

There are no absolute extrema on ℝ because

```math
\lim_{x\to-\infty}f(x)=-\infty,
\qquad
\lim_{x\to+\infty}f(x)=+\infty.
```

### 4. Information for the sketch

Factor the polynomial:

```math
f(x)=(x-1)(x^2-2x-2).
```

The x-intercepts are

```math
x=1-\sqrt3,\qquad x=1,\qquad x=1+\sqrt3.
```

The graph rises from the lower left to the local maximum (0,2), falls through (1,0) to the local minimum (2,-2), and then rises toward the upper right.

Mark both critical points with horizontal tangents and mark the three x-intercepts.

For additional shape information,

```math
f''(x)=6x-6.
```

Thus, the graph changes from concave down to concave up at the inflection point (1,0).
