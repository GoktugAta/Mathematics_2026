# Problem 7. A Trigonometric Function

## Question

On [0,2π], find the intervals of monotonicity and the extrema of

```math
f(x)=\sin x+\cos x.
```

Include the endpoints of the interval and compare the function values at the critical points and at the endpoints.

## Solution

Angles are measured in radians.

### 1. Finding critical points

```math
f'(x)=\cos x-\sin x
=\sqrt2\cos\left(x+\frac\pi4\right).
```

Within (0,2π), the derivative vanishes at

```math
x=\frac\pi4,\qquad x=\frac{5\pi}4.
```

### 2. Monotonicity

| Interval | Sign of f'(x) | Behavior |
|---|---|---|
| (0,π/4) | Positive | Increasing |
| (π/4,5π/4) | Negative | Decreasing |
| (5π/4,2π) | Positive | Increasing |

### 3. Comparing critical points and endpoints

| x | f(x) |
|---|---|
| 0 | 1 |
| π/4 | √2 |
| 5π/4 | −√2 |
| 2π | 1 |

Therefore,

```math
\boxed{\text{Global maximum }\sqrt2\text{ at }x=\frac\pi4},
```

```math
\boxed{\text{Global minimum }-\sqrt2\text{ at }x=\frac{5\pi}4}.
```

These are also the interior local maximum and minimum, respectively.

Neither endpoint gives a global extremum. If local extrema are defined relative to the restricted domain [0,2π], x=0 is a one-sided local minimum and x=2π is a one-sided local maximum.

The graph starts at height 1, rises to √2, falls to −√2, and rises back to 1.
