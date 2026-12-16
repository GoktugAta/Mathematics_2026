# Problem 2. A Parabola from the Perspective of the Derivative

## Question

For

```math
f(x)=x^2-4x+1,
```

find the minimum using the derivative.

Compare the result with the vertex form and explain why both approaches lead to the same point.

## Solution

### 1. Finding the critical point

Differentiate:

```math
f'(x)=2x-4.
```

Setting f'(x)=0 gives

```math
2x-4=0,
\qquad x=2.
```

### 2. Checking the derivative sign

For x<2, the derivative is negative, so f is decreasing.

For x>2, the derivative is positive, so f is increasing.

Therefore, the function has an absolute minimum at x=2:

```math
f(2)=4-8+1=-3.
```

Hence,

```math
\boxed{\text{Minimum value }-3\text{ at }(2,-3)}.
```

### 3. Comparing with vertex form

Complete the square:

```math
f(x)=x^2-4x+4-4+1=(x-2)^2-3.
```

Since (x-2)²≥0,

```math
f(x)\geq-3,
```

with equality only when x=2.

Thus, the vertex form gives the same minimum point:

```math
\boxed{(2,-3)}.
```

### 4. Why the methods agree

The derivative identifies where the function changes from decreasing to increasing.

The vertex form identifies where the nonnegative squared term becomes zero.

Both describe the same lowest point of the upward-opening parabola. At this point, the tangent is horizontal because f'(2)=0.
