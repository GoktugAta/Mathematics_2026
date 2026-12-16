# Problem 8. The Second Derivative

## Question

For

```math
f(x)=x^4-4x^2,
```

find the local extrema, intervals of convexity and concavity, and inflection points.

Sketch the graph and mark all the identified features on it.

## Solution

### 1. Critical points and local extrema

Differentiate:

```math
f'(x)=4x^3-8x=4x(x^2-2).
```

The critical numbers are

```math
x=-\sqrt2,\qquad x=0,\qquad x=\sqrt2.
```

The derivative sign chart is

| Interval | Sign of f'(x) | Behavior |
|---|---|---|
| (-∞,-√2) | Negative | Decreasing |
| (-√2,0) | Positive | Increasing |
| (0,√2) | Negative | Decreasing |
| (√2,∞) | Positive | Increasing |

Therefore, the local minima are

```math
\boxed{(-\sqrt2,-4),\qquad(\sqrt2,-4)}.
```

They are also global minima because

```math
f(x)=(x^2-2)^2-4\geq-4.
```

The local maximum is

```math
\boxed{(0,0)}.
```

There is no global maximum.

### 2. Convexity and concavity

The second derivative is

```math
f''(x)=12x^2-8.
```

Its zeros are

```math
x=\pm\sqrt{\frac23}.
```

Let α=√(2/3). Then:

| Interval | Sign of f''(x) | Curvature |
|---|---|---|
| (-∞,-α) | Positive | Convex, or concave up |
| (-α,α) | Negative | Concave down |
| (α,∞) | Positive | Convex, or concave up |

### 3. Inflection points

The second derivative changes sign at both candidate points, so both are inflection points.

Since x²=2/3 there,

```math
f(x)=\frac49-\frac83=-\frac{20}{9}.
```

Thus, the inflection points are

```math
\boxed{
\left(-\sqrt{\frac23},-\frac{20}{9}\right),
\qquad
\left(\sqrt{\frac23},-\frac{20}{9}\right)
}.
```

### 4. Sketch information

The function is even, so its graph is symmetric about the y-axis.

Its zeros follow from

```math
f(x)=x^2(x-2)(x+2):
```

they are x=−2, 0, and 2. The graph crosses the x-axis at ±2 and touches it at the local maximum (0,0).

Both ends tend to positive infinity. Draw a symmetric W-shaped curve through the zeros, mark the two minima and central maximum, and mark the curvature changes at the two inflection points.
