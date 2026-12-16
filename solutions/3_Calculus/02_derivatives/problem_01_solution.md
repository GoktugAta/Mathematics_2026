# Problem 1. Derivative of a Polynomial and the Slope of a Tangent Line

## Question

For

```math
f(x)=3x^5-2x^3+7x-4,
```

find f'(x).

Then compute f'(0) and f'(1), determine the signs of the obtained values, and explain what they say about the slope of the tangent line to the graph at these two points.

## Solution

### 1. Differentiating the polynomial

Apply the power rule to each term:

```math
\frac{d}{dx}x^n=nx^{n-1}.
```

Thus,

```math
f'(x)=3(5x^4)-2(3x^2)+7-0.
```

Therefore,

```math
\boxed{f'(x)=15x^4-6x^2+7}.
```

The constant term has derivative zero.

### 2. Evaluating at x=0

```math
f'(0)=15(0)^4-6(0)^2+7=\boxed{7}.
```

This value is positive, so the tangent line at x=0 rises from left to right.

The point on the graph is (0,f(0))=(0,-4), and the tangent line is

```math
y-f(0)=f'(0)(x-0).
```

Hence,

```math
y=7x-4.
```

### 3. Evaluating at x=1

```math
f'(1)=15(1)^4-6(1)^2+7
=15-6+7
=\boxed{16}.
```

This value is also positive, so the tangent line at x=1 rises from left to right.

Since

```math
f(1)=3-2+7-4=4,
```

the tangent line at (1,4) is

```math
y-4=16(x-1),
```

or

```math
y=16x-12.
```

### 4. Comparing the tangent slopes

The derivative gives the slope of the tangent line at the specified x-coordinate.

Both slopes are positive. Since 16>7, the tangent at x=1 is steeper than the tangent at x=0 when the axes use the same scale.

These derivative values describe the local slopes at the two points; they are not the heights of the graph.
