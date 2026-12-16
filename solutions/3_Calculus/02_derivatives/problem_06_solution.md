# Problem 6. Product Rule and Trigonometry

## Question

For

```math
f(x)=x\sin x+\cos x,
```

compute the derivative and simplify the result.

Then compute f'(0) and interpret the direction of the tangent line at that point.

## Solution

Angles are measured in radians.

### 1. Applying the product rule

The term x sin x is a product. Therefore,

```math
\frac{d}{dx}(x\sin x)
=1\cdot\sin x+x\cos x.
```

Also,

```math
\frac{d}{dx}\cos x=-\sin x.
```

Combining the derivatives gives

```math
f'(x)=\sin x+x\cos x-\sin x.
```

The sine terms cancel, so

```math
\boxed{f'(x)=x\cos x}.
```

### 2. Evaluating at x=0

```math
f'(0)=0\cos0=\boxed{0}.
```

Thus, the tangent line has zero slope and is horizontal.

### 3. Finding the tangent line

The point on the graph is determined by

```math
f(0)=0\sin0+\cos0=1.
```

Using the point-slope equation:

```math
y-f(0)=f'(0)(x-0),
```

we obtain

```math
\boxed{y=1}.
```

Therefore, the tangent at (0,1) is parallel to the x-axis.
