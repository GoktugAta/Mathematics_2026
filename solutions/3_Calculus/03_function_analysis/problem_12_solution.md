# Problem 12. A Function with an Absolute Value

## Question

Analyze

```math
f(x)=|x^2-4|.
```

First sketch x²−4, then explain the effect of the absolute value. Indicate the points where the derivative does not exist and justify the reason geometrically.

## Solution

### 1. Starting with the parabola

The graph of y=x²−4 is an upward-opening parabola with vertex (0,−4) and zeros at x=±2.

It is negative between −2 and 2 and nonnegative outside that interval.

### 2. Applying the absolute value

The absolute value reflects the part below the x-axis upward and leaves the rest unchanged.

Therefore,

```math
f(x)=
\begin{cases}
x^2-4, & |x|\geq2,\\
4-x^2, & |x|<2.
\end{cases}
```

The domain is ℝ, and the function is even and continuous everywhere.

### 3. Differentiability

Away from x=±2,

```math
f'(x)=
\begin{cases}
2x, & x<-2\text{ or }x>2,\\
-2x, & -2<x<2.
\end{cases}
```

At x=−2, the one-sided derivatives are

```math
f'_-(-2)=-4,\qquad f'_+(-2)=4.
```

At x=2, they are

```math
f'_-(2)=-4,\qquad f'_+(2)=4.
```

The slopes do not agree, so the derivative does not exist at x=−2 or x=2.

Geometrically, reflecting the negative part creates sharp corners at (−2,0) and (2,0).

### 4. Monotonicity and extrema

| Interval | Sign of f'(x) | Behavior |
|---|---|---|
| (-∞,-2) | Negative | Decreasing |
| (-2,0) | Positive | Increasing |
| (0,2) | Negative | Decreasing |
| (2,∞) | Positive | Increasing |

The points (−2,0) and (2,0) are global minima because f(x)≥0.

The point (0,4) is a local maximum. There is no global maximum because f(x) tends to positive infinity at both ends.

### 5. Sketch

Keep the outer arms of y=x²−4. Replace its middle portion by the downward-opening arc y=4−x² between x=−2 and x=2.

Mark the corner minima (−2,0), (2,0), and the smooth local maximum (0,4).
